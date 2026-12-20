# ADR-004 - Custom Sensor Breakout PCBAs

**Status:** Implemented | **Date:** 2026-09-11 | **Zone Boundary:** Edge Hardware (G2 Modular Sensor Harness → Component Level)

---

## Context

The station fleet originally relied on off-the-shelf sensor modules and pre-built breakouts. That approach broke down quickly when key parts disappeared:

1. **DHT22 End-of-Life:** After building 8 stations, I could no longer source additional DHT22 units or spares to expand the fleet. Investigation led to the **SHT40** (with an embedded protective cover), which was a much better fit for the environment.
2. **BME690 Discontinuation & Cost:** Later, the **BME690** was no longer offered. Needing roughly 10 outdoor-capable units to keep the fleet uniform, paying ~$20 per breakout was already stretching a tight budget.

Both events proved that building around specific vendor breakouts created a fragile supply-chain dependency. This procurement dependency also translated at a smaller level to the 10uF capacitors being unavailable, but these becoming 'end of life' signals that they will not be returning and must be replaced in new designs.

## The Decision

Rather than defending the existing sensor architecture, I committed to replacing discontinued breakouts with standalone surface-mount/bare sensor chips mounted on **custom breakout PCBAs** designed to plug into the modular sensor harness (ADR-003). Going forward, custom breakouts are the default protection mechanism against components going out of service because they can be swapped out on the gerbers and fabricated with the new model. 

**Explicit Exception:** The **SCD41 (CO2)** sensor remains an off-the-shelf module due to component cost.

## Alternatives Considered (and Why They Were Rejected)

| Option | Risk Level | Reason |
| :--- | :--- | :--- |
| **Hoarding / buying NOS (New Old Stock) of EOL modules** | High | Only delays the inevitable; inconsistent quality, inflated pricing, and still leaves the fleet unexpandable long-term. DHT22 sensors are erratic anyway. |
| **Swapping to different off-the-shelf retail breakouts** | Medium | High per-unit cost (~$20+ for outdoor-rated barometric sensing parts across 10+ stations) and repeats the exact same vendor discontinuation risk later. |
| **Redesigning the entire station harness per sensor change** | High | Defeats the modularity achieved in ADR-003 and forces costly enclosure/board revisions every time a part goes EOL. |

## Consequences & Trade-Offs

* **Positive:**
  * Insulates the fleet from third-party breakout discontinuations by standardizing the mechanical/electrical footprint at the harness level.
  * Upgraded sensing quality and environmental resilience (e.g., moving from DHT22 to the covered SHT40).
  * Lowers per-unit expansion cost across a 10+ station fleet compared to retail outdoor breakouts.
  * Preserves the modular twist-interlock pagoda harness design without forcing another enclosure redesign.
* **Negative / Accepted Costs:**
  * Adds ongoing PCBA layout, fabrication, and small-batch assembly overhead whenever a sensor is migrated or replaced.
  * Requires maintaining firmware drivers/calibration offsets for each newly introduced sensor chip.
  * Leaves one intentional inconsistency in the fleet (the off-the-shelf SCD41 exception) to respect budget constraints.

## [Harding Manifesto Alignment](https://github.com/the-charles-harding/systems-manifesto)

* **Principle 2 (Decoupling):** Decouples the station's physical harness from any single vendor's breakout board layout or lifecycle.
* **Principle 5 (Failure Is a First-Class State):** Treats supply-chain EOL and part discontinuation as inevitable failure modes, absorbing them gracefully instead of defending legacy hardware.

### Tensions / Trade-Offs Against the Manifesto
* **Minimalism vs. Self-Reliance (Principle 3):** Designing custom breakout PCBAs introduces more fabrication and assembly steps than buying plug-and-play modules, accepted to eliminate external breakout discontinuation risk and keep fleet expansion affordable.
* **Consistency vs. Pragmatism (SCD41 Exception):** Keeping the SCD41 as an off-the-shelf module breaks fleet-wide uniformity, intentionally accepted because the cost of custom CO2 integration outweighs the benefit at this scale.