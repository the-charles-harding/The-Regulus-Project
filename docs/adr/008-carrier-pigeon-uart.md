# ADR-008 - Carrier Pigeon & The Scribe

**Status:** Accepted | **Date:** 2026-12-19 | **Demarcation:** Core (Air-Gapped K3s) → Egress Relay

---

## Context

The project requires outbound alerting mechanisms without exposing a return path. Simply connecting the project to the internet would breach the air gap, so this required evaluating possible egress options and their security/reliability trade-offs.

## The Decision

I chose the **Carrier Pigeon & Scribe direct UART** architecture (`TX` of Scribe → `RX` of Pigeon, with shared `GND`)—an internal K3s-based node writing one-way to an external, stateless Raspberry Pi Zero relay—rather than the **"Drawbridge"** (connecting the WAN port of the project router), in order to preserve strict physical isolation.

## Alternatives Considered and Intentionally Prevented Implementations

| Option | Risk Level | Reason |
| :--- | :--- | :--- |
| **Bluetooth (Serial) between Scribe and Pigeon** | Medium | Bidirectional radio protocol; allows the Pigeon to talk back to the Scribe if compromised. |
| **Storing SMTP secrets on the Pigeon** | High | Breaks statelessness and leaves credentials at rest on an internet-connected edge device; secrets belong in Kubernetes Secrets (injected at runtime) and never touch a code repository or the Pigeon's disk. |
| **Connecting WAN port of project router ("Drawbridge")** | Critical | Breaches the air gap we worked so hard to build. Wi-Fi was intentionally removed as a protection mechanism against air-gap infiltration. |
| **Pico W + W5500 Ethernet Bridge** | Low–Medium | Adds unnecessary hardware, SPI wiring, and MicroPython TLS/SSL complexity compared to full Linux Python on a Pi Zero. |

## Consequences & Trade-Offs

* **Positive:**
  * Physical one-way data flow; no wire is connected to the Scribe's `RX` pin (Pin 10).
  * The Carrier Pigeon remains completely stateless—credentials exist only in memory for the duration of the SMTP handshake.
  * 115,200 baud transfers a 500-character JSON packet in ~43 ms, leaving wide margin against cable noise while remaining negligible next to SMTP latency.
* **Negative / Accepted Costs:**
  * No delivery confirmation or retry feedback loop back to the Scribe (fire-and-forget by design).
  * Requires physical access to the Scribe and Pigeon to update or debug serial framing.
  * Common ground (`GND`) wire still electrically couples the two boards (mitigated as a future upgrade path via an optocoupler or optical isolator).

## Verification & Hardening

* [ ] **Physical Check:** Confirm no conductor is attached to Scribe Physical Pin 10 (`GPIO15 / RXD`) or Pigeon Physical Pin 8 (`GPIO14 / TXD`).
* [ ] **Radio Hardening:** Wi-Fi and Bluetooth disabled on the Scribe (`dtoverlay=disable-wifi`, `dtoverlay=disable-bt`).
* [ ] **Log Safety:** Ensure malformed JSON or exception handlers on the Pigeon never print raw payloads or `pword` fields to stdout/journald.
* [ ] **Packet Validation:** Verify missing or empty keys (`server`, `port`, `sender`, `pword`, `message`, `recipient`, `subject`) are dropped cleanly without crashing the listener.

## [Harding Manifesto Alignment](https://github.com/the-charles-harding/systems-manifesto)
* **Principle 2 (Decoupling):** Separates the air-gapped compute core from external SMTP via a narrow, newline-delimited JSON contract.
* **Principle 3 (Minimalism as a Defensive Strategy):** Two jumper wires instead of a wireless stack or router uplink.
* **Principle 5 (Failure Is a First-Class State):** Loss of outbound alerting or internet access does not impair core observation or telemetry storage.

### Tensions / Trade-Offs Against the Manifesto
- **Failure Visibility vs. Strict Isolation (Principle 5):** The fire-and-forget unidirectional UART guarantees a compromised Pigeon cannot reach back into K3s, but it intentionally blinds the Scribe to whether an alert actually sent or failed.
- **Minimalism vs. Custom Relay Protocol (Principle 3):** Using two jumper wires removes wireless stacks and router uplinks, though maintaining a custom newline-delimited JSON contract and listener introduces minor bespoke maintenance.