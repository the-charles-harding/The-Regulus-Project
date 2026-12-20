# ADR-006 - Carrier Board Battery Failure (G3 Battery-Powered Probe Requirement)

**Status:** Implemented | **Date:** 2026-10-28 | **Zone Boundary:** Edge Hardware (G2 Carrier Board → G3 Battery-Powered Probes)

---

## Context

A simple field experiment exposed a critical survivability gap in the G2 station fleet: powering an existing station from **four AA batteries in series** through a switching regulator down to 3.3V failed outright after just a few hours. Pulling roughly **250 mA max every cycle** (including RX and TX), the G2 carrier boards could not sustain operation on AAs and typically died the moment the grid cut power to their wall warts. The max current wasn't the problem in the experiment. The 20-30mA idle current is the problem.

This wall-wart dependency was a critical vulnerability. Storms routinely knock out grid power right before the most important environmental moments to observe.

## The Decision

Rather than forcing oversized battery packs onto the high-draw G2 carrier boards, I established a new hardware requirement for the third generation: **a dedicated, low-power sensing instrument (the G3 Probe class) capable of running on 3–4 AA batteries for at least 7 days** (ideally 30 days, though a 30-day grid outage implies much larger problems).

## Alternatives Considered (and Why They Were Rejected)

| Option | Risk Level | Reason |
| :--- | :--- | :--- |
| **Leaving G2 stations strictly on wall warts** | Critical | Guarantees loss of telemetry right when grid power drops—typically during the peak of a storm. |
| **Running G2 carrier boards on 4× AA batteries** | Critical | Experimentally proven to fail; ~30 mA quiescent current draw kills the pack within a few hours and provides no substantial outage survivability. |
| **Adding bulky UPS / large Li-ion packs to every G2 station** | Medium | High cost on a zero-dollar budget, unnecessary bulk for tight placements (like the crawlspace which is hard to get to), and introduces battery management/safety overhead across 10+ locations. |

## Consequences & Trade-Offs

* **Positive:**
  * Directly drove the creation of the **G3 Probe** tier (e.g., ATtiny-based, stripped-down battery nodes) capable of surviving multi-day grid outages.
  * Unlocks placements with zero mains power access, such as the crawlspace and remote perimeter spots.
  * Protects storm-peak observation continuity without buying expensive UPS hardware for every G2 station.
* **Negative / Accepted Costs:**
  * Introduces a **second edge hardware generation** (G3 probes alongside G2 stations), increasing firmware, PCB, and maintenance surface area.
  * Battery-powered probes trade continuous high-frequency telemetry and full sensor suites for strict power budgets and sleep cycles.
  * Requires manual battery swaps/monitoring over multi-day outages.

## [Harding Manifesto Alignment](https://github.com/the-charles-harding/systems-manifesto)

* **Principle 5 (Failure Is a First-Class State):** Treats grid power loss during severe weather as an expected operating condition rather than an edge case, designing dedicated hardware to stay alive when the wall warts go dark.
* **Principle 3 (Minimalism as a Defensive Strategy):** Strips the G3 probe tier down to the bare minimum power draw needed for 7-day AA autonomy.

### Tensions / Trade-Offs Against the Manifesto
* **Minimalism vs. Fleet Complexity (Principle 3):** Adding a separate G3 probe class increases the number of hardware generations and designs to maintain—an accepted trade-off because the G2 carrier boards physically could not meet the battery-survival requirement.