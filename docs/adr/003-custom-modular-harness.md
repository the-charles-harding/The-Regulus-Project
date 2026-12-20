# ADR-003 - Custom Modular Sensor Harness PCBAs

**Status:** Implemented | **Date:** 2026-09-07 | **Zone Boundary:** Edge Hardware (G2 Sensor Stand / Carrier Interface)

---

## Context

In earlier station builds, sensors such as the DHT22 and their mounting HATs were physically glued directly into the sensor stand, and the stand was wired to the compute module. While this provided excellent mechanical rigidity, it turned routine maintenance into a nightmare: when a single sensor drifted, failed, or needed replacement with a different module, repairing it meant destroying or painstakingly stripping the assembly instead of swapping a component.

## The Decision

I chose to design a **Custom Modular Sensor Harness PCBAs** to group all sensing elements onto a single board within a hat, allowing dead or aging sensors to be swapped cleanly without disturbing the enclosure, wiring, or carrier board. This means re-designing new enclosures for every second generation station. (At this point there are 10.)

## Alternatives Considered (and Why They Were Rejected)

| Option | Risk Level | Reason |
| :--- | :--- | :--- |
| **Glued-in sensors / permanently bonded HATs** | High | Turns every sensor failure into a destructive repair; increases station downtime and risks damaging adjacent hardware during removal. |
| **Point-to-point hand wiring / loose DuPont jumpers** | High | Fragile under vibration, thermal cycling, and outdoor humidity; prone to intermittent contact faults and reversed-pin mistakes during field swaps. |
| **Replacing the entire station stand on sensor failure** | Medium | Wasteful, slow, and defeats the purpose of moving to maintainable, repeatable edge hardware. Extremely high cost on a zero dollar budget. |

## Consequences & Trade-Offs

* **Positive:**
  * Turns sensor replacement from a destructive bench repair into a quick, repeatable modular swap.
  * Reduces station downtime and eliminates accidental damage to the surrounding enclosure or carrier board.
  * Standardizes the physical/electrical interface across stands, setting the stage for later custom breakout PCBAs (ADR-004).
  * Quick access to the sensing modules via a better 'twist interlock' mechanism for the pagoda shield.
* **Negative / Accepted Costs:**
  * Slightly less absolute physical rigidity than a permanently glued-in assembly; connectors must be accounted for mechanically.
  * Adds connector/harness BOM cost, additional design/fab iterations, and potential contact-oxidation failure points in humid environments.
  * Puts all sensors beneath one pagoda shield.

## [Harding Manifesto Alignment](https://github.com/the-charles-harding/systems-manifesto)

* **Principle 2 (Decoupling):** Separates consumable, drift-prone sensing elements from the structural stand and carrier board.
* **Principle 5 (Failure Is a First-Class State):** Treats sensor degradation and failure as an inevitable lifecycle event by optimizing for fast, non-destructive replacement rather than permanence.

### Tensions / Trade-Offs Against the Manifesto
* **Minimalism vs. Maintainability (Principle 3):** Adding a dedicated modular harness PCBA and connectors introduces more physical parts and potential contact failure points than a direct, glued-in connection—an accepted trade-off to eliminate destructive repairs and shorten recovery time.