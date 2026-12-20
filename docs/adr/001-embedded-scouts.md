# ADR-001 - Embedded Scouts (Custom Carrier PCBA)

**Status:** Implemented | **Date:** 2026-06-27 | **Zone Boundary:** Edge (G2 Carrier Board) → Radio Demarcation (915 MHz LoRa)

---

## Context

The first-generation compute/sensor stands rely on a full Linux SBC (Raspberry Pi) to capture and process telemetry directly as part of the K3s cluster. Nodes connecting over Wi-Fi and powerline adapters struggle to maintain reliable links. Wi-Fi range limits prevented these stations from reliably observing key locations—such as the Den and the Patio—needed for indoor/outdoor correlation.

## The Decision

I chose the **Custom Carrier Board → LoRa Ingress** architecture (encrypted 915 MHz LoRa packets) to decouple field observation from the compute infrastructure, moving sensing off full Linux SBCs onto embedded microcontrollers with custom carrier PCBAs.

## Alternatives Considered (and Why They Were Rejected)

| Option | Risk Level | Reason |
| :--- | :--- | :--- |
| **Keeping full Linux Raspberry Pi stations (G1)** | Critical | Wi-Fi/powerline range limits block Patio and Den coverage needed for indoor vs. outdoor correlation; SD cards and full OS stacks increase field failure modes and maintenance overhead. |
| **Bare Raspberry Pi Pico W (Wi-Fi)** | Critical | Relies on the same range-limited Wi-Fi demarcation; fails to solve coverage or decouple the field fleet from the local network. |
| **Adding Wi-Fi mesh extenders / repeaters** | Medium | Increases infrastructure complexity, power draw, and RF attack surface while leaving edge nodes tied to a high-overhead network stack. |
| **Off-the-shelf consumer LoRa / weather stations** | Medium | Closed firmware, unverified telemetry integrity, and lack of control over encryption, packet structure, and sensor calibration. |

## Consequences & Trade-Offs

* **Positive:**
  * Eliminates full OS stacks and SD card corruption at the physical edge, drastically shrinking attack surface and maintenance burden.
  * Extended range of up to a mile or more (line-of-sight), enabling reliable observation in the Den, Patio, and perimeter locations.
  * Frees up the retired G1 Raspberry Pi units to be re-absorbed into Zone 1 as ephemeral K3s worker nodes.
  * Creates a standardized, repeatable hardware platform (carrier board) that later enabled G3 probe spin-offs.
* **Negative / Accepted Costs:**
  * Significant development overhead building custom encryption, LoRa framing, and LLC8 modulation.
  * Steep initial learning curve with little prior experience in PCBA design.
  * Steep initial learning curve with no prior formal experience in RF engineering.

## [Harding Manifesto Alignment](https://github.com/the-charles-harding/systems-manifesto)

* **Principle 2 (Decoupling):** Separates physical sensing from K3s compute via a narrow, one-way 915 MHz RF demarcation.
* **Principle 3 (Minimalism as a Defensive Strategy):** Strips away full Linux operating systems, Wi-Fi stacks, and SD cards at the edge in favor of dedicated bare-metal/embedded microcontrollers.
* **Principle 5 (Failure Is a First-Class State):** Eliminates SD card wear and Wi-Fi dropouts as single points of failure for remote observations.

### Tensions / Trade-Offs Against the Manifesto
* **Minimalism vs. Bespoke Complexity (Principle 3):** Removing Linux and Wi-Fi simplifies the *runtime* attack surface, but custom PCBA design, LoRa framing, and LLC8 modulation intentionally increase *development and maintenance* complexity. This trade-off is accepted to eliminate ISP/Wi-Fi coupling and gain deterministic control over the physical edge.