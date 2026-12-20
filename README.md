# The Regulus Project

> **Air-gapped building science instrument telemetry cluster. | Architectural Trial-By-Fire for Charles Harding**

The Regulus Project is a 30+ node, defense-in-depth sensing and compute mesh designed to maintain continuous, trustworthy observation through multi-day power and ISP outages. Built around the principles of the [Harding Systems Design Manifesto](https://github.com/the-charles-harding/systems-manifesto), every tier isolates failure, minimizes attack surface, and eliminates reliance on external cloud authority.

The project was launched by Charles Harding on March 15, 2026, to answer "Why was it humid in the bathroom?" Having proven its core architecture under real storm conditions (with documented amendments in the ADRs below), the platform now compiles building-science observations capturing how severe weather impacts the properties it monitors.

*Note: This repository publishes high-level architecture, design decisions, and validation outcomes. Proprietary PCB schematics, firmware internals, and RF modulation implementations are intentionally omitted.*

---

## High-Level System Topology (Last Updated 12/20/2026)


```mermaid
flowchart LR
    subgraph Z2["Zone 2: 433 MHz Contributing Edge"]
        W3P["3rd-Party Weather Stations (×2)\n(Broadcast Telemetry)"]
    end

    subgraph Z3["Zone 3: 915 MHz SF-A 'Probe' Edge (G3)"]
        P3["Custom LoRa Probes (x5)\n(ATtiny / Battery ≤ 1 wk)"]
    end

    subgraph Z4["Zone 4: 915 MHz SF-B 'Station' Edge (G2)"]
        ST2["Custom LoRa Stations (x15)\n(G2 Carrier Board / Pico)"]
    end

    subgraph RD["Radio Demarcation\n(Separates fleet & infrastructure)"]
        RX433["433 MHz RF"]
        RXA["915 MHz LoRa SF-A"]
        RXB["915 MHz LoRa SF-B"]
    end

    subgraph Z1["Zone 1: Compute Infrastructure\n(Regulus Gold / Debian Trixie ARM64)"]
        K3S["Ephemeral Worker Nodes (x7) (K3s)\n(Re-absorbed from G1 Stations;\nLabel- & Peripheral-Driven)"]
        

        subgraph RO["SubZone R: Internal Network Core"]
            ROUT["Main Router\nEthernet support only."]
            SW["Distribution Switch"]
            CP_NODE["K3s Control Plane and Data Host/Local Registry\n(Cluster Scheduling & State | Air-Gapped Container Images | Data Host backed by RAID array)"]
        end

        subgraph Z0["SubZone C: Infrastructure Core\n(Regulus Gold / Debian Trixie ARM64)"]
            INF["GPS-Based NTP Server\n& Local DNS Host"]
            CP["Carrier Pigeon (Pi Zero)\n(Isolated Egress Relay)"]
        end
    end

    
    
    EXT["Internet (WWW)\n(Physical WAN External Connection. For image replications, dependency ingestion during builds)"]

    SAT["GPS Satellites"]

    W3P --> RX433 --> K3S
    P3 --> RXA --> K3S
    ST2 --> RXB --> K3S

    K3S <--> CP_NODE

    K3S <--> SW
    CP_NODE <--> SW
    INF <--> SW
    ROUT <--> SW
    ROUT <-.-> |Optional / Drawbridge Mostly Disconnected | EXT

    SAT --> INF
    
    
    K3S -->|Unidirectional UART\nTX → RX Only| CP
    CP -->|External SMTP\nOutbound Alerts| EXT

    style RD stroke-dasharray: 5 5,fill:transparent
    style EXT stroke-dasharray: 5 5,fill:transparent

```

## Architectural Decision Tree
Every major design choice in Regulus traces back to a concrete constraint or failure mode discovered in the field:
```mermaid
flowchart LR
    
    Origin["Why was it humid\nin the bathroom?"]

    subgraph Edge["Edge Track (Scouts & Hardware)"]
        ini["Design G1 Stations"]
        Q1{"Should edge scouts\nrun an OS?"}
        D1["ADR-001: Embedded Scouts\n(Custom Carrier PCBA)"]
        
    end

    subgraph Infra["Infrastructure Track (Core & Transport)"]
        inf["Design Infrastructure\n(Multi-Arch arm64 / amd64)"]
        Q3{"How should field data\ncross the property?"}
        D3["ADR-002: Custom RF Bridge\n(SNR/RSSI Telemetry)"]
    end

    subgraph Convergence["Demarcation & Convergence (G2 → Ingress)"]
        G2["G2 Stations & Gateways\n(Increase Range and Observability)"]
    end


    subgraph Edge2["Edge Track (Scouts & Hardware)"]
        Q8{"Is it easy\nto replace a\nbroken sensor\n in a stand?"}
        D8["ADR-003: Custom\nModular Sensor\nHarness PCBAs"]

        Q2{"Can we reliably\nprocure sensor breakouts?"}
        D2["ADR-004: Custom\nSensor Breakout PCBAs"]

        Q6{"G1 clocks drifting during\nHurricane Isaias outage.\nRetire G1?"}
        out["Retired G1 Stations\nin favor of G2"]

        Q7{"Can we deploy\na station to\nthe crawlspace?"}
        D7["ADR-006: Carrier Board Battery Failure (G3 Requirement)"]
    end

    subgraph Infra2["Infrastructure Track (Core & Transport)"]
        Q9{"What does\n'Calibration'\nmean?"}
        D9["ADR-005: Defining 'Calibration'"]

        Q4{"How to prevent clock drift\nwithout internet (NTP)?"}
        D4["ADR-007: G2 Air-Gap Sync\n(On-Prem NTP Server)"]

        Q5{"How should alerts leave\nan air-gapped cluster?"}
        D5["ADR-008: Carrier Pigeon & The Scribe"]
    end

    Origin --> ini
    Origin --> inf

    ini --> Q1 -->|No: eliminate SD failure\n& attack surface| D1
    G2 --> Q2 -->|No: supply & cost risk| D2

    inf --> Q3 -->|Reject Wi-Fi: range,\npower & ISP coupling| D3

    D1 --> G2
    D3 --> G2
    G2 --> Q8
    G2 --> Q9


    Q7 --> | No | D7
    out --> Q7

    Q8 -->|No| D8
    Q9 -->|No| D9
    G2 --> Q6 -->|Yes| out
    G2 --> Q4 -->|G1 drifted during\nISP loss| D4
    D4 --> Q5 -->|Reject Bluetooth:\nbidirectional radio risk| D5

    style Edge fill:transparent,stroke-dasharray: 5 5
    style Infra fill:transparent,stroke-dasharray: 5 5
    style Convergence fill:transparent


```


## Architecture Decision Records (ADRs)

| ID | Goal | Status | Summary |
| :--- | :--- | :--- | :--- |
| [**ADR-001**](docs/adr/001-embedded-scouts.md) | Embedded Scouts (Custom Carrier PCBA) | Implemented | Moved sensing off full Linux SBCs onto bare-metal/embedded microcontrollers with custom carrier PCBAs to eliminate SD card failures, shrink attack surface, and extend range via 915 MHz LoRa. |
| [**ADR-002**](docs/adr/002-custom-rf-bridge.md) | Custom RF Bridge (SNR/RSSI Telemetry) | Implemented | Replaced Wi-Fi with a custom 915 MHz LoRa RF bridge surfacing real-time SNR/RSSI link telemetry to decouple field transport from ISP outages and diagnose signal degradation. |
| [**ADR-003**](docs/adr/003-custom-modular-harness.md) | Custom Modular Sensor Harness PCBAs | Implemented | Replaced glued-in DHT22/HAT assemblies with modular sensor harness PCBAs and twist-interlock pagoda shields so failed sensors swap cleanly without destructive repairs. |
| [**ADR-004**](docs/adr/004-custom-sensor-breaks.md) | Custom Sensor Breakout PCBAs | Implemented | Pivoted from retail breakouts to custom standalone sensor breakouts (e.g., SHT40, barometric chips) to insulate the fleet from EOL discontinuations and high per-unit costs. |
| [**ADR-005**](docs/adr/005-defining-calibration.md) | Defining 'Calibration' | Implemented | Assigned calibration offsets to infrastructure while keeping raw edge readings immutable (`read_value` vs. `calibrated_value`), anchored to onsite thermostat, KDHN, and EUF references. |
| [**ADR-006**](docs/adr/006-battery-failure.md) | Carrier Board Battery Failure (G3 Requirement) | Implemented | After 20–30 mA idle draw killed 4× AA packs in hours, established the low-power G3 Probe class targeting 7+ days (ideally 30) on 3–4 AA batteries for storm survivability. |
| [**ADR-007**](docs/adr/007-gps.md) | G2 Air-Gap Sync (On-Prem NTP Server) | Implemented | Deployed a GPS-disciplined NTP server in SubZone C as the sole local time authority for infrastructure, preventing backward clock jumps on air-gapped reboots. |
| [**ADR-008**](docs/adr/008-carrier-pigeon-uart.md) | Carrier Pigeon & The Scribe | Accepted | Enforced physical air-gap egress using a unidirectional 2-wire UART (`TX → RX`, `RX` disconnected on Scribe) into a stateless Pi Zero relay with ephemeral K8s-injected credentials. |

## Validated Field Evidence

Architecture is only as good as its behavior under failure. Live storm telemetry and post-mortems are archived in the [Building Science Observations](https://github.com/the-charles-harding/building-science-observations) repository. A few examples include:
- **LPS003 — Hurricane Isaias (Oct 2026):** Validated continuous observation through multi-day ISP outage on UPS backup; confirmed G2 stations maintained zero relative clock drift while G1 stations drifted.
- **LPS002 — Low Pressure System 002 (Oct 2026):** Verified MSLP-calibrated barometric telemetry and hydrostatic groundwater intrusion correlation.
- **LPS001 — Tropical Storm Arthur (Jun 2026):** Baseline multi-station atmospheric capture.

## Key Constraints & Trade-Offs (Non-Technical)

- **Cost / BOM Target:** Built on a near-zero budget—retired G1 Raspberry Pi stations were re-absorbed into Zone 1 as ephemeral K3s workers rather than replaced, and custom sensor breakouts were adopted specifically to avoid paying ~$20+ per retail outdoor sensor across a 10+ station fleet.
- **Maintainability:** Designed for single-maintainer survivability—modular twist-interlock pagoda harnesses turn dead sensor swaps into quick field replacements without rebuilding stands, and immutable raw telemetry (`read_value`) allows central offset recalculations without reflashing edge nodes.
- **Deliberate Compromise:** Retained the **SCD41 (CO2)** sensor as an off-the-shelf module rather than designing a custom breakout, intentionally breaking fleet-wide uniformity because the cost of custom CO2 integration outweighed the benefit at this scale. (Similarly, calibration relies on relative external references—thermostat, KDHN, EUF—rather than a NIST-traceable lab standard.)

###### © 2026 Charles Harding / The Regulus Project