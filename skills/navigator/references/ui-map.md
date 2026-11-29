# LoadSense UI map

Mapped live on 21 Nov 2026 (three passes: workspace; Solar, Battery, Presentation and profile dashboard; accessibility labels and hourly profile inputs). Load-row, scenario and revision actions now carry accessible labels: target them by label with `find`, never by position. Section/group row chevrons and kebabs, and profile-card icons, are still unlabelled.

## Global left rail (top to bottom)
Logo (`/`), Projects, Occupancy Profiles, Portfolio, Capacity Intelligence, Panel Designer, Account. Bottom: Help, settings, dark-mode toggle.

## Projects list `/projects`
- Heading "Projects", button **New Project**.
- Textbox "Search projects..." (filters live), category filter combobox ("All categories": Residential, Large Residential, Commercial, Mixed Use ...).
- Cards are links: category chip, name, description, "Updated {date}". Hidden kebab button per card.
- Pagination: "Showing 1–9 of N", "Items per page" combobox, page buttons.

## Project workspace `/projects/{id}`

### Header row
| Control | Notes |
|---|---|
| Project name + kebab | project settings |
| **Scenarios** button | accessible name `Scenarios: {active scenario}` (e.g. "Scenarios: Baseline") |
| **Revisions** button | visible label shows the ACTIVE revision (e.g. "P01 Initial", "P03") |
| Editing / Analysis / Presentation | view mode toggle |
| Export PDF | report |
| **Run Analysis** | recalculates and saves worst-case month |

### Scenarios dialog (click Scenarios)
- Title "Scenarios" with **Add scenario**.
- One row per scenario: name button (click to switch), then labelled actions: `Favourite scenario: {name}` / `Set as favourite`, `Edit scenario: {name}`, `Duplicate scenario: {name}`, `Delete scenario: {name}` (disabled for Baseline and the favourite).
- **Compare scenarios** button at the bottom.
- Escape closes.

### Revisions dialog (click Revisions)
- **Add revision**: "A new revision freezes the current one and carries all scenarios forward." Treat as a checkpoint; confirm with the user before adding (it freezes the current revision).
- One row per revision (e.g. "P01 Initial · Current"); click to switch. `Rename revision: {name}`.
- Compare button: "Create a second revision to compare checkpoints" (disabled until two revisions exist).
- Escape closes.

### Tabs: Loading | Solar | Battery

### Electrical Loads panel (Loading tab)
Toolbar: **Find load**, **Collapse all**, **Add Section**, **Add Group**, **Add Load**.

**Section row** (transformer/supply): collapse chevron, editable name textbox (e.g. "Existing TX"), summary text "Design: X kW · Y kVA · Diversified: X kW · Coincident: X kW · N loads", enable switch, **Add Group**, kebab.

**Group row**: chevron, editable name textbox, "CF: 0.8" badge, enable switch, **Add Load**, kebab. Below: "X kW / Y kVA" and checkbox **Group Coincidence Factor** with a numeric value box.

**Load row** (collapsed): chevron, type icon, name, summary (e.g. "5000 m² @ 12/20 W/m²", "1 × 500 kW", "20 chargers @ 7 kW", "200 kW thermal"), kW (blue), "/ kVA". Right-hand actions, all labelled with the load name:
- `Disable load: {name}` (green power icon; reversible; label flips to enable when off)
- `Move load to a different group: {name}`
- `Duplicate load: {name}`
- `Delete load: {name}` (red) → always confirm with the user first
Use `find` with the exact label, e.g. "Duplicate load: Offices".

**Load expanded** (area-based example):
Description · Floor Area (m²) · Flat Diversity Factor (checkbox) · Lighting (W/m²) · Small Power (W/m²) · Quantity · Power Factor · **Occupancy Profile** (searchable combobox) · **Group** (combobox "Section → Group").
Other load types show their own fields (rating, count, thermal kW, COP etc.): read the expanded form with `read_page` before editing.

**Occupancy Profile combobox**: search box "Search occupancy profiles"; "No profile"; section "Profiles used in this project" then "Other profiles"; each option has an "Open {name} in a new tab" link (`/profile/{id}`).

### Site Totals block
Total Design Demand · Total Apparent Power · Diversified Max Demand · Diversified Apparent Power · Coincident Max Demand · Coincident Apparent Power · Current (Design) · Current (Coincident) · Spare Capacity % · Phase (Three Phase).

### Further blocks (scroll)
- **Power Density & Energy Use Intensity**: "Annual energy ({year})", method label **"End-use annual estimates"**, "Saved run: X kWh grid import." Expandable **"Energy assumptions, warnings and battery balance"**: battery charging/discharging kWh, "EV charging: X kWh", "Legacy estimate for reference: X kWh", method notes, then one line per apartment and EV load (e.g. "1-Bed Apartment: 15,144 kWh/year. Heating: 20°C indoors, -4°C outdoors; HDD base 15.5°C. Selected from 80 W/m² thermal heat loss…"). Fields: Auto Area, Override (m²), checkboxes "Include EV loads in density & EUI", "Include spare capacity in W/m2", "Net of solar & battery (W/m2 only)". Results: Total Power Density, Diversified Power Density, **Electricity consumption EUI** (kWh/m²/a, excludes EV unless the EV box is ticked), **Allocated grid-import intensity**.
- Power Factor Correction (collapsible).
- **Grid Capacity Negotiator**: per-section peak kVA, time-band table (e.g. 06:00–08:00 284 kVA), Derating %, Max Size, Required Capacity, Suggested Substation, Utilisation %.

### Right column
- KPI cards: **GROSS** (undiversified), **DIVERSIFIED** (group sum with CF), **COINCIDENT** (worst-case month or after battery), **SOLAR** (MWh/yr).
- **24-Hour Demand Profile**: section selector ("Entire Site" or a section), kW/kVA switch, "Copy chart as image". Series: Gross Demand, Solar PV, Adjusted Demand, Battery SOC. "Show Battery Debug Data" expands an hourly table.
- **Load Breakdown by Type** bar chart (Rooms, Discrete, Heating, EV).
- **Insights**: peak kW and time, solar, battery, EV, HVAC, Portfolio Benchmark.

## Solar tab (Solar PV engine v3)
Heading "Solar PV Systems": "One PV system per scope. Each system models a separate array." **Add another** adds an array.
System card: name "Solar PV 1" (pencil to rename), scope chip (e.g. "· Section: Main TX"), enable switch, delete (red).
Fields: **Scope** (combobox: "Whole site", "Section: {name}", "Group: {name}"; "What is scope?" help), **System Size (kWp)**, **Location** (combobox; "Solar weather data sources" info button beside the label), **Orientation**, **Tilt Angle (°)**, **Shading Factor (0-1)**, **Performance Ratio (PR)**, **Latitude (°) - Optional Override**.

**Performance Ratio = OTHER losses only.** Help text under the field: "Other system losses (inverter, wiring, soiling). Generic crystalline-silicon temperature and low-light effects, plus angular reflection, are modelled separately using representative hourly radiation and NOCT 45°C, even at PR 1. Exclude these modelled losses from the PR you enter." Typical PR on this basis is about 0.88. Projects set up before v3 often carry PR about 0.8, which double-counts temperature losses and under-predicts PV by roughly 5 to 10%.

**Location**: heading "United Kingdom", then "UK average" and 26 UK regions (Thames, South East England, Southern England, South West England, Severn England, Severn Wales, Midlands, West Pennines England, West Pennines Wales, North West England, South West Scotland, Borders England, Borders Scotland, North East England, East Pennines, East Anglia, Wales, West Scotland, East Scotland, North East Scotland, Highland, Western Isles, Orkney, Shetland, Northern Ireland). International locations appear only once ticked in **Account → Climate Locations** (individual cities grouped by continent: 476 cities across 199 countries; also controls heating/cooling degree-day locations; "Show UK locations in Workspace dropdowns" toggle). It is an account-wide setting: ask before changing it. UK irradiance is SAP 10.2 Table U3; international uses NASA POWER climatology. Each UK region has a named representative weather point, shown in the export note (e.g. "Thames: London representative point, 51.500°N, 0.120°W, 2024"). Orientation options: North (N), North-East (NE), East (E), South-East (SE), South (S), South-West (SW), West (W), North-West (NW). Southern-hemisphere arrays are supported for ticked international cities. UK results run about 5 to 6% below PVGIS 5.3 (SARAH3) for the same tilt, orientation and system loss; this is accepted. Compare like for like: LoadSense PR 0.8 ≈ PVGIS 20% loss, PR 0.88 ≈ PVGIS 12% loss.

Annual Summary (text): ANNUAL GENERATION (MWh), SPECIFIC YIELD (kWh/kWp), PEAK MONTH, CO2 SAVED (tonnes). Insight line on the workspace: "{X} kWp PV system - {Y} MWh/year".
Monthly Generation bar chart: values only as hover tooltips. Typical Day Profile: month combobox, caption "Typical day: X kWh total generation".
Insight warning "Solar is generating without offsetting the assessed demand in this view. Check its connection and scope." = the PV scope has little or no enabled demand (e.g. PV on a section while the active loads sit in groups outside sections). Treat it as a finding.
"Whole site" PV in a project with groups outside any section is assigned to the **Unsectioned connection** for export.

### Solar export assessment (Solar tab, below Typical Day Profile)
Intro: "Set a maximum grid export for each connection or load group. Limits apply after solar and battery dispatch."
Status chip: **"Saved limits match"** or **"Saved limits differ"** (unsaved/un-run edits).
"EXPORT LIMITS" region: one row per **Unsectioned connection** ("Independent connection"), each **section** ("Substation section") and each **load group** ("Load group"). Each row:
- switch labelled `Enable export limit for {scope}` when off, `Disable export limit for {scope}` when on
- text field `{scope} maximum grid export in kW`, **disabled while the switch is off**
Note: "Disabled means no cap; 0 kW means zero export." followed by the weather point, coordinates and year used for annual timing.

**Setting a limit (verified):** click the switch on FIRST, wait 1 to 2 seconds for the field to enable, then triple-click the field, type the value, press Tab, and read the value back (`find` the field, or read its value). `form_input` reports success but the field stays at 0; typing immediately after the switch click can also leave 0. If it reads 0, triple-click, type and Tab again. After editing, the chip shows "Saved limits differ" and a banner reads "Export settings have changed since this report was calculated. Run Analysis to refresh these figures".

"ANALYSIS RESULTS":
- Header "Design day · Assessed design day — {month}; hourly average kW, not annual energy timing."
- Headline: "Export limit would be exceeded on N modelled days (H hours); X MWh curtailed (Y% of PV generation)."
- Table columns: Scope · Export (kWh) · Curtailed (kWh) · Curtailed (%) · Peak surplus (kW) · Hours over · Days over. Rows: Site totals; SECTIONS (each section, Unsectioned connection); GROUPS (each group, plus "Ungrouped / shared PV").
- **Peak surplus is the TOTAL surplus before the cap**, not the amount above it. Say which you mean.
- "REPRESENTATIVE DAY · HOURLY PROFILE" table (text): Hour · Surplus kW · Export kW · Curtailed kW · Status ("Within limit" or exceeded). This is the design day only; curtailment on it can be 0 while annual curtailment is large.
Order each hour: PV meets its own scope's demand → that scope's battery charges (Solar Only) → export → curtailment above the limit. Group limits apply first, then net section limits; section curtailment is shared pro rata to contributing PV surplus. Internal transfers are not grid export; separate sections are not netted.
Annual PV timing (export, curtailment, import energy only) uses NASA POWER 2024 daily clearness for the location, normalised to monthly totals, each hour bounded by the higher of clear-sky and bright-diffuse output. Design-day peaks are unaffected.

## Battery tab
Heading "Battery Storage Systems": "One battery per scope. Each battery dispatches against its own demand profile." Empty state: button **Add battery** (text says "Add another"). After the first battery: **Add another**; while a battery is scoped to Whole site the page says "To add another, change the existing system's scope from Site to a section or group first."
A new battery defaults to Scope **Whole site**, Capacity 100 kWh, Max Power 50 kW, Charge Mode **Grid + Thresholds (peak shaving)**, Initial SOC 50%. Always set scope and mode deliberately.
Battery card: name, scope chip, enable switch, delete. Fields: **Scope**, **Capacity (kWh)**, **Max Power (kW)**, **Charge Mode** (three options), then mode fields, **Initial State of Charge (%)**.
Charge Mode options:
- **Solar Only (charge from excess PV)**: field **Discharge Threshold (%)** ("Discharge when demand exceeds this % of peak", default 80). Warning "No enabled PV at this scope (…)" if the scope has no PV; it will never charge.
- **Grid + Thresholds (peak shaving)**: **Grid Charge Lower (%)** (default 30), **Grid Charge Upper (%)** (default 50), **Discharge Threshold (%)** (default 80).
- **Time Set Points (charge/discharge windows)**: 24 labelled hour buttons `Hour HH:00: idle|charge|discharge`, all **idle** when the mode is first chosen. One click on idle → charge, two → discharge, three → idle. **Clear all** resets. Read the schedule back from the labels. **Dispatch strategy**: "Even spread" (with "Apply even-spread to": Charge only / Charge + Discharge / Discharge only) or "Max power per window (advanced)" (numeric kW per window; empty/0 = Max Power).
Battery Summary (text): CAPACITY, MAX POWER, DAILY CYCLES, PEAK SHAVING kW (%). Charts: State of Charge Profile, Charge / Discharge Profile.
Battery dispatch is lossless and state of charge carries across the year. LoadSense has NO export-aware or forecast-led dispatch and NO hot-water diverter: never present results as if it had.
Observed behaviour (test case: 150 kWp, 30 kW group export cap, 100 kWh / 50 kW battery): Solar Only recovered about 0.3 MWh of 31 MWh curtailment but cut grid import sharply (it fills from early surplus below the cap); Time Set Points charging 10:00 to 16:00 recovered about 2 MWh but raised grid import versus Solar Only, consistent with drawing grid power in charge windows when PV surplus is short. Always report curtailment AND grid import together.

## Presentation mode (header toggle)
Client-facing view, no load editor. Switch back to **Analysis** when finished.
- KPI cards: COINCIDENT DEMAND ("After battery storage"), SOLAR GENERATION (MWh/y), PEAK SHAVING (kW).
- 24-Hour Demand Profile (Gross Demand, Solar, Adjusted Demand, Battery SOC). Hover gives a tooltip with all four values for that hour.
- Solar Utilisation (needs Run Analysis), Demand Reduction (% diversified vs total).
- Monthly Energy Breakdown: stacked bars Base Load / Heating / Cooling / Solar Generation / Battery Discharge; **Split** / **Net** toggle; Copy chart as image.
- Collapsible **EV Load Management ({n} chargers)**: chargers, charger rating, load management mode (e.g. Fair Share), Static Bank Limit (A and kW), Peak EV Demand, "Smart override" flag, 24-hour EV chart, and a text **Hourly Breakdown** table (Hour / Active / Demand kW / EV Charging kW/ch).
- Collapsible **3D Energy Flow Visualisation**.
- The Coincident Demand card states its basis under the label (e.g. "Gross design basis · December"). Quote that basis with the number; a gross-basis figure is before battery adjustment, so it can differ from the after-battery coincident figure in Analysis.

## Occupancy profile library `/profile` (dashboard)
Header: **Add Templates**, **Import Meter Data**, **New Profile**. Search "Search profiles...". Category filter: All categories, Uncategorised, Education, Healthcare, Hospitality, Industrial, Large Residential, Mixed Use, Office, Other, Parks & Leisure, Residential, School, Transport.
Cards (newest first) are links to `/profile/{id}` once rendered (wait ~3 s; before that the tree shows no cards). Each card: name, "Category • Manual/Meter", sparkline, duplicate icon (unlabelled, first button in the card), kebab (unlabelled, second button: menu **Edit Profile**, **Share**, **Delete**), open chevron. "Items per page" plus page buttons.

### Profile editor (Edit Profile / New Profile): 4-step wizard, saves only on the last step
1. **Details**: Name, Category (+ "Add custom category").
2. **Daily**: base 24-hour curve (bars). Presets: Flat (0.5), Daytime, Evening, All Day (1.0). Expand **Enter hourly values** for 24 number inputs labelled `daily occupancy at HH:00` (00:00 to 23:00, values 0 to 1); typing updates the bars. Use `form_input` on each. READ the exact base curve here too.
3. **Weekly**: per day Mon–Sun a slider + text box (0–1) and **Customise** to give that day its own hourly curve.
4. **Monthly**: Jan–Dec text boxes (0–1). Final button **Save Changes**.
Navigation: **Next** / **Back** (the numbered step buttons do not jump ahead), **Cancel** or Close to discard. To READ weekly/monthly factors exactly, open Edit Profile, step through with Next, read the text boxes, then Cancel.

## Single profile `/profile/{id}`
Header: name, "Category • Source". Tabs:
- **Daily Profile**: average daily chart from 05:00 with 2-hour rolling trend.
- **Diversity**: "Diversity Curve", weighted weekly average of all day curves (raw multiplier). "View day" selector: All (base curve), Monday ... Sunday.
- **By Weekday**: "Energy Consumption by Day of Week", Bar/Heatmap toggle. Manual profiles show weekday scaling only; meter profiles show actual kWh.
- **By Month**: "Energy Consumption by Month", Bar/Heatmap. Manual = monthly scaling factors; meter = actual monthly totals.
- **Export**: "Hourly Diversity Factors" text table (05:00 → 04:00) + **Download CSV**. The only tab with numbers as text.
Export PDF top right.

## Help Centre `/app/help`
Title "Help Centre". Search box, sort ("Recommended"), category chips: All, Getting Started, Projects, Occupancy Profiles, Analysis & Renewables, Troubleshooting.
- **Interactive Sandbox Demo** card → panel with **Open Sandbox** (`/sandbox/demo`) and "Open in new tab". Sandbox covers sections and groups, every load type, duplicate/move/toggle/delete, Run Analysis, Solar PV, Battery, insights, presentation view, PDF reports.
- Guide cards: title, category, description, duration and step count, **Watch** and **Steps** buttons. Steps opens a text list of numbered steps with timestamps; the URL becomes `/app/help?guide={slug}`; "Copy link" gives a shareable link.
- **Still Need Help?** card → "Book Technical Support Session" (external booking page).

## Metrics that differ by design (not errors)
- **Solar share**: Insights gives the reduction in demand on a typical day (e.g. 5%); Presentation's Solar Utilisation gives the share of total annual site consumption met by solar (e.g. 14.5%). Different measures; do not report them as inconsistent.
- **Coincident demand**: gross design basis (before battery) vs after battery storage. Always quote which basis.
- **Demand Reduction** (Presentation): diversified vs total demand, not a battery or solar effect.

## What the cards and charts actually show
- **Group and load cards** show each item's own worst-case demand (its own peak hour and month), NOT its contribution at the site or section peak. The page notes this under the Presentation charts. Never read a card figure as a share of the peak; use the formula in the navigator skill.
- **Section hourly demand** is only shown in the 24-Hour Demand Profile chart: select the section, then hover each hour for the tooltip value. Record values in a table as you go.
- **Spare capacity**: the Spare Capacity % in Site Totals can be carried into transformer and substation figures. Check it before any comparison with a supply limit.

## EV load management engine
- With load management (e.g. Fair Share) and an import limit, the engine fills spare capacity up to the **import limit minus the reserve**. A section can therefore sit exactly at that cap: the cap, not the EV profile, sets the peak.
- Consequences: changing the EV profile may not lower the section peak, and can raise the site total by shifting charging into other hours. Test, do not assume.
- What EV actually draws each hour is in the engine's **Hourly Breakdown** table (Presentation → EV Load Management), not the EV group card.
- "No profile" on an EV load is NOT a flat full load as it is for other load types; the engine dispatches it. Read the Hourly Breakdown before describing it.
- Smart override lets EV exceed the Static Bank Limit, but only within the import limit.

## Practical notes
- After creating or editing a profile, **reload the project page** before assigning it; otherwise the new profile is missing from the Occupancy Profile dropdown.

## Annual energy method (End-use annual estimates)
- **Apartment loads**: fixed equivalent full-load hours on existing inputs: lighting 1,000 h, small power 1,800 h, diversified cooking 150 h, hot water 400 h, × quantity.
- Apartment heating = thermal kW × 24 × HDD ÷ (20°C − local 99.6% winter design temperature) ÷ COP × quantity.
- HDD base is automatic from thermal heat loss per m² (heating kW ÷ apartment area): 10°C at or below 10 W/m², 15.5°C at or above 30 W/m² (or if unknown), straight-line between.
- Apartment heating **Location** is a list of 10 UK weather stations (Aberdeen Dyce, Aughton, Belfast, Birmingham, Finningley, Hemsby, Jersey, Leuchars, London Gatwick, Oban).
- Occupancy profiles distribute annual energy in time; they do not change annual totals. Quantity multiplies energy.
- Standalone heating and cooling, discrete and room loads keep the previous method (standalone heating/cooling: eight equivalent full-load hours a day).
- Energy is an estimate, not a calibrated consumption forecast.

## EV load form
Fields: Description · Flat Diversity Factor · EV INFRASTRUCTURE: Number of Chargers, Charger Rating (kW), Min Charging Rate (kW), Allocation Strategy (e.g. Fair-share) · LOAD MANAGEMENT: Static Bank Limit (A), checkbox **"Enable Smart Override"** · EV IMPORT HEADROOM: Apply Limit To (e.g. Substation Section), Substation Import Limit (A), Reserve Margin (value + unit) · summary (connected load, static bank limit in A and kW, import limit) · **"Annual charging use"** combobox · Power Factor · Occupancy Profile · Group.
**Annual charging use** options and per-charger allowances: "Domestic, one car per charger" 2,200 · "Workplace or office" 3,600 (no weekends) · "Hotel or overnight destination" 5,000 · "Car park or retail destination" 10,000 kWh/yr · "Rapid or hub (≥50 kW)" = rated kW × annual utilisation % × 8,760 (needs a charger rating of at least 50 kW). Shows "Estimated annual energy" and "Per-charger allowance". Annual energy only: it does NOT change peak demand, charger sizing or load management. With no occupancy profile, EV annual energy uses representative workplace timing.

## Apartment load form
Apartment Size (m²) · Lighting (W/m²) · Small Power (W/m²) · Cooking (kW, shows diversified value) · Hot Water (kW) with **DS439 Diversity** option and hot water profile (e.g. "HWA DG1 2018 Profile") · Heating: Mech. Load (kW), COP, Elec. Load (kW), **Location** (UK station) · Apply Coincidence Factor · Quantity · Power Factor · Occupancy Profile · Group.

## General behaviour (engine and UI)
- Click **Run Analysis twice**, a few seconds apart, before reading results; then read.
- After a LoadSense deploy, **reload** any open LoadSense tab; old tabs can show stale annual results.
- If results don't change after an edit, reload and re-run before concluding anything. Always read inputs back to confirm they saved.
- Solar, export-limit and battery settings are **per scenario**: set them in every scenario you compare.
- Disabled loads show an "OFF" badge with struck-through values.
- Scenario row labels include `Set scenario as favourite: {name}` and `Favourite scenario: {name}`.

## Compare scenarios (Scenarios menu → Compare scenarios)
Dialog: "Compare saved gross and adjusted peaks for each scenario in the current revision." Gross and adjusted peaks exclude spare capacity; times refer to kVA peaks. Columns: Scenario (with solar engine label, e.g. "Solar: monthly diffuse / hourly conversion (v3)", and "Active" chip), Gross peak (kVA, month · hour), Adjusted peak, Annual kWh (saved grid import) with the annual method label ("End-use annual estimates" or "Previous end-use annual estimates") and "Legacy estimate", Notes (from the scenario's Rename dialog).
Warning "Mixed annual energy methods — these annual figures are not like-for-like." means at least one scenario's saved run predates the current method: re-run that scenario (Run Analysis twice) before comparing annual figures.
Rename scenario dialog (`Edit scenario: {name}`): **Name** and **Notes (optional)**. Duplicates are named "{name} (Copy)"; a "Scenario duplicated" toast appears and the copy becomes active.
Card note: the Coincident KPI may read "Gross design basis · {month} · Higher battery-charging peak" when grid charging raises the design peak.
