# ADR-002 - Custom RF Bridge (SNR/RSSI Telemetry)

**Status:** Implemented | **Date:** 2026-07-23 | **Zone Boundary:** Radio Demarcation (915 MHz LoRa) → Zone 1 Compute Infrastructure

---

## Context

Even after deciding to move sensing off full Linux SBCs (ADR-001), the core infrastructure still needed a reliable transport layer to move field telemetry across the property. Relying on Wi-Fi introduced three unacceptable failure modes: inadequate range across outdoor/perimeter zones, high power draw for remote nodes, and direct coupling to ISP/home-network hardware. Furthermore, without physical link telemetry (SNR/RSSI), diagnosing weak placements or environmental RF attenuation during storms would be pure guesswork.

## The Decision

I chose a **Custom RF Bridge** operating at 915 MHz LoRa—built with deterministic framing and native **SNR/RSSI link telemetry** attached to every ingested packet—rather than using consumer Wi-Fi, cellular, or opaque off-the-shelf gateways.

## Alternatives Considered (and Why They Were Rejected)

| Option | Risk Level | Reason |
| :--- | :--- | :--- |
| **Property-wide Wi-Fi / Mesh Network** | Critical | Poor range across exterior structures, high power overhead for planned battery nodes, and direct coupling to ISP/router uptime. |
| **Cellular / LTE Modems at the Edge** | High | Ongoing recurring costs, external carrier dependency, high power draw, and breaks the air-gapped, cloud-free core requirement. |
| **Off-the-shelf LoRaWAN / Closed Gateways** | Medium | Heavyweight network-server stack, limited visibility into raw framing, and no straightforward path for custom encryption or lightweight one-way ingestion. |
| **Raw RF Without Link Telemetry (No SNR/RSSI)** | Medium | Silent packet loss; impossible to distinguish hardware failure from antenna orientation, foliage, or storm-induced attenuation. |

## Consequences & Trade-Offs

* **Positive:**
  * Decouples field-to-core transport completely from ISP outages and home Wi-Fi hardware.
  * Capturing **SNR and RSSI** on every packet turns the RF layer itself into an observable diagnostic tool (making weak placements and weather-induced signal degradation visible in real time).
  * Enforces a narrow, one-way **Radio Demarcation** boundary before data ever enters the K3s compute core.
  * Significantly lower power footprint than Wi-Fi, paving the way for G2 stations and planned battery-powered G3 probes.
* **Negative / Accepted Costs:**
  * Requires maintaining custom bridge firmware, packet parsing, and framing logic rather than using an off-the-shelf protocol stack.
  * Introduces RF-specific debugging challenges (antenna tuning, placement, interference, and multi-zone spreading-factor separation).

## [Harding Manifesto Areas of Alignment](https://github.com/the-charles-harding/systems-manifesto)

* **Principle 2 (Decoupling):** Decision establishes a strict Radio Demarcation layer between the physical edge fleet and Zone 1 compute infrastructure.
* **Principle 3 (Minimalism as a Defensive Strategy):** Replaces bidirectional TCP/IP and Wi-Fi stacks at the edge with minimal, one-way RF transport.
* **Principle 5 (Failure Is a First-Class State):** Surfacing SNR/RSSI telemetry ensures link degradation is measurable before a node goes completely dark.

### Tensions / Trade-Off Areas Against the Manifesto
* **Minimalism vs. Bespoke Complexity (Principle 3):** Removing Wi-Fi simplifies the network attack surface and removes ISP coupling, but building a custom RF bridge with custom framing introduces maintenance complexity that rests entirely on a single maintainer.
* **Minimalism vs. Observability (Principles 3 & 5):** Including SNR/RSSI metadata adds slight airtime and parsing overhead compared to bare sensor payloads, accepted so link degradation is measurable before a node goes dark.