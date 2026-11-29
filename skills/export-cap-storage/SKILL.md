---
name: export-cap-storage
description: "Tests how much solar curtailment battery storage can recover under a grid export cap in LoadSense, comparing a no-storage baseline, Solar Only batteries and Time Set Points batteries in duplicated scenarios. Use when the user mentions an export limit, export cap, G99 or DNO export restriction, curtailment, curtailed PV, days over the export limit, or asks whether batteries can absorb surplus solar."
---

# Export cap and storage study

Load `navigator` and `change-impact` first. Read `navigator/references/ui-map.md` → "Solar export assessment" before starting.

## 0. Frame it (one round of questions if unknown)
- Export cap value(s) and where they apply: section, load group or Unsectioned connection.
- Battery options to test: where they connect (per home / per group, or per section), capacity (kWh) and power (kW).
- Which scenario to start from. Never edit Baseline or the favourited scenario; work in duplicates.

## 1. Baseline: no storage
1. Duplicate the starting scenario: "Export cap – no storage".
2. Solar tab: confirm PV scope, size, Location and **PR on the other-losses basis** (about 0.88; flag and ask if below about 0.85).
3. Battery tab: disable or remove batteries in THIS duplicate only.
4. Solar export assessment: switch the limit on, triple-click the field, type the cap, Tab, read it back. Confirm "Saved limits match" after running.
5. Run Analysis twice. Record: headline (days over, hours over, MWh and % curtailed), the scope row (Export kWh, Curtailed kWh, Curtailed %, Peak surplus, Hours over, Days over), annual "Saved run" grid import, Annual Generation.

## 2. Option A: Solar Only batteries
1. Duplicate the baseline: "Export cap – Solar Only".
2. Add batteries at the agreed scope, Charge Mode "Solar Only (charge from excess PV)". A Solar Only battery needs PV in its own scope or it never charges.
3. Re-check the export limit is still set (settings are per scenario). Run twice, record the same fields.
Expect limited gains: Solar Only batteries charge from any surplus as soon as it appears, so they often fill before midday, before the cap is reached.

## 3. Option B: Time Set Points
1. Duplicate the Solar Only scenario: "Export cap – Time Set Points".
2. Charge Mode "Time Set Points (charge/discharge windows)". Set charge on the hours where the representative-day table shows surplus over the cap (start around 10:00 to 17:00), discharge into the evening demand; read back the 24 `Hour HH:00: …` labels.
3. Run twice, record the same fields. Try one or two window variants if time allows; keep each in its own duplicate.

## 4. Compare and report
Table, one row per scenario:

| Scenario | Curtailed MWh | Curtailed % | Days over | Hours over | Grid import MWh | Export MWh |
|---|---|---|---|---|---|---|

- Chart Pattern F (`chart-patterns.md`): curtailed MWh by option, labelled with % and days over.
- Lead with the best option and the MWh it recovers versus the baseline.
- State Peak surplus as total surplus before the cap, not the excess over it.
- Note the annual timing basis (the weather point, coordinates and year in the export note) and that the design-day table can show no curtailment while annual curtailment is large.

## What LoadSense cannot model (always state this)
- No export-aware or forecast-led battery dispatch: batteries do not "see" the cap or tomorrow's weather.
- No hot-water diverter or other dump loads.
- Battery dispatch is lossless; real round-trip losses would reduce recovered energy.
- Annual PV timing is a normalised representative year, not measured site weather or instantaneous compliance.
Never attribute results for those strategies to LoadSense. If the user wants them, say they need a separate tool or a manual estimate, and label it as such.

## Guardrails
- Every option lives in its own duplicated scenario; export limits and batteries must be set in each.
- Results are indicative and must be checked by a competent engineer.
