# ADR-005 - Defining 'Calibration'

**Status:** Implemented | **Date:** 2026-09-18 | **Zone Boundary:** Infrastructure Core (Data Ingestion & Storage)

---

## Context

Since the beginning of the project, a core question remained unresolved: **"How do I know my reference is trustable?"** Without a clear definition of calibration and a designated source of truth, swapping sensors (ADR-004), comparing indoor vs. outdoor zones, or trusting historical trends risked silently baking bias into the dataset.

## The Decision

I established two non-negotiable rules for calibration across the Regulus fleet:

1. **Infrastructure Owns Offsets; Raw Data Is Immutable:** Calibration offsets are applied by the **infrastructure**, never on the edge device—and the **original raw reading shall never be suppressed or overwritten** with a "calibrated" value.
2. **Designated Reference Sources:** The **onsite thermostat**, **KDHN**, and **EUF** airport meteorology stations serve as the trustable reference sources used on calibration day. 

I performed 'mass calibration' of the fleet roughly two hours after finalizing this decision via offsets. Everything before this date was uncalibrated raw data submitted by the edge. There is a 'calibrated_value' and a 'read_value' stored for each observation in the database. 'read_value' is populated by the stations/probes while calibrated_value is populated by applying the configured offset (default is zero) to the supplied 'read_value' at ingestion time.

## Alternatives Considered (and Why They Were Rejected)

| Option | Risk Level | Reason |
| :--- | :--- | :--- |
| **Hardcoding calibration offsets in edge firmware** | High | Requires reflashing field nodes whenever a reference shifts or a sensor ages; hides the true raw hardware output. |
| **Overwriting raw readings with calibrated values in storage** | Critical | Destroys ground truth permanently; if a reference or offset formula is later found flawed, historical data cannot be recovered or recomputed. |
| **Relying on a single ad-hoc sensor as the "golden" reference** | Medium | Creates a single point of systemic bias without an external, independently maintained anchor. |

## Consequences & Trade-Offs

* **Positive:**
  * Guarantees an immutable audit trail: raw sensor readings are always preserved alongside any computed offsets.
  * Offsets can be revised, invalidated, or recalculated centrally in infrastructure without touching a single field node.
  * Establishes a repeatable, documented calibration-day baseline anchored to external, independent references (thermostat, KDHN, EUF).
* **Negative / Accepted Costs:**
  * Slightly increases storage and query complexity because both raw and calibrated values/offsets must be retained and managed.
  * Calibration remains anchored to *relative* external stations (thermostat, KDHN, EUF) rather than a NIST-traceable lab standard—accepted given the zero-dollar budget. Distance is significant and elevation varies between sites. 
  * Requires disciplined periodic re-calibration as sensors age and drift.

## [Harding Manifesto Alignment](https://github.com/the-charles-harding/systems-manifesto)

* **Principle 2 (Decoupling):** Separates physical observation (edge) from interpretive correction (infrastructure).
* **Principle 5 (Failure Is a First-Class State):** Treats sensor drift and reference uncertainty as permanent realities by never destroying the underlying raw measurement.

### Tensions / Trade-Offs Against the Manifesto
* **Minimalism vs. Data Integrity (Principle 3):** Retaining both raw readings and calibration offsets adds minor storage and processing overhead compared to storing a single "final" number, accepted to guarantee historical reversibility and trust.