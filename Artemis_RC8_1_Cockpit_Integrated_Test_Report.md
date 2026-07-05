# Artemis RC8 Public Demo GIS + Actuals

## Delivery

- Build: `Artemis_DEP_Sewer_Utility_Intelligence_Bridge_RC8_Public_Demo_GIS_Actuals_Clean.html`
- Baseline: RC7.3 East Village GIS
- Visual reference: Cockpit v1 (2), presentation language only
- Test date: June 14, 2026
- RC8 SHA-256: `ae5b66691eee0ede6dcd952b19ad84e8990149a884075ed478da79e7a0658342`

## Change Log

- Added a cleaner public cockpit using the Section & the Spine narrative, grouped color system, and model-to-cashflow pipeline.
- Added a full-screen main narrative landing page that opens by default in Public Mode.
- Added a live Section-and-Spine hero, ten-step value chain, six-capability matrix, six professional viewpoints, and operational launch bay.
- Connected narrative proof points to the live RC8 geometry, estimate, schedule, data mode, CPI/SPI, field/cost/claim counts, and control gate.
- Added Public Mode by default and Dev Mode through `?dev=1` or `Ctrl+Alt+D`.
- Hid formula audit, offline QA, RC7 QA, handoff, and low-level capture controls from the public interface without deleting them.
- Upgraded Field Log to the Actuals & Claims Demo Studio.
- Added deterministic field completion, actual cost, and claim/payment application datasets.
- Added controlled, cost-overrun, schedule-delay, payment-lag, plan-only, and field-import modes.
- Added CSV import/export for all three datasets and JSON bundle import/export.
- Added actuals/claims KPIs, charts, reconciliation checks, and control-alert integration.
- Fed representative claim approvals and payments into cashflow while keeping earned value quantity-based.
- Replaced the final capture preset with an Actuals & Claims control story.
- Preserved and clarified public-safe disclaimers.

## Preserved

- RC7.3 East Village GIS and OpenStreetMap workflow
- 736 ft coordinate alignment reconciled to the 740 ft model
- Schematic GIS fallback and GeoJSON export
- Parametric geometry, QTO, cost codes, SOV, and ERP exports
- Construction sequence, Gantt, schedule playback, EVM, and cashflow
- Executive Control Room, Capture Studio, and 60-second demo
- DEP Standards Lens and public boundary language
- Clickable element intelligence and model question marks
- Native Canvas fallback and local persistence compatibility

## Public / Dev Boundary

Public Mode opens with the main narrative page and keeps the executive dashboard, model, controls, DEP lens, ERP, schedule, EVM, Actuals & Claims, risk, GIS, presentation guide, capture, demo, and boundary language.

Dev Mode restores formula audit, raw exports, offline QA, RC7 runtime QA, handoff/regression content, and detailed capture controls.

The narrative page can be reopened with the `Story` button. Its launch actions enter the live model, GIS, schedule, Actuals & Claims, DEP Standards Lens, Executive Control Room, and Capture Studio.

## Actuals & Claims

The studio supports:

- Field Completion Reports linked to activity, cost code, segment, station, inspection, and playback day
- Actual Cost Records using L/M/C/S/E/R categories and source-document links
- Claim and Payment Application records with claimed, approved, retained, paid, pending, and disputed states
- Twelve reconciliation checks with PASS, INFO, WATCH, and ACTION REQUIRED severities
- Source labels that distinguish `demo`, `user`, and `imported` records
- Demo-only clearing that does not mutate the stored user/import registers

All generated records are labeled representative demonstration data and are not payment certification, official agency approval, or contract reconciliation.

## Test Results

### Static

- JavaScript parse: PASS, 16 inline scripts
- Duplicate HTML IDs: PASS, 376 source IDs
- Guarded event-binding IDs: PASS, 100 bindings, 0 missing
- Duplicate function review: PASS; repeated local names are isolated inside separate IIFEs
- RC7.3 source preservation: PASS; original SHA-256 remains `201d7d49675d4cc451fd721d843fd186b1a5633039ff1eed48473dfa2f01ae9b`

### Embedded Runtime QA

- 23 checks
- 23 PASS
- 0 WARN
- 0 FAIL

### Public / Dev

- Public default and diagnostic hiding: PASS
- Main narrative opens by default in Public Mode: PASS
- Dev Mode bypasses the narrative landing page: PASS
- Narrative live metrics and operational launch actions: PASS
- Neutral `demo-plan` status with no missing-actuals warning: PASS
- `field-actuals` missing/stale controls retained: PASS
- `?dev=1`: PASS
- `Ctrl+Alt+D`: PASS

### Scenario Playback

- Controlled: CPI 0.99, SPI 1.00
- Cost overrun: CPI 0.86, SPI 1.01
- Schedule delay: CPI 0.90, SPI 0.81
- Payment lag: $1,669,798 modeled unpaid cash gap
- Same seed regeneration: PASS, identical KPI output

### GIS / Fallback

- OpenStreetMap: PASS, Leaflet panes and ten alignment/asset paths rendered
- Coordinate/model reconciliation: PASS, 736 ft vs 740 ft, 4 ft difference
- No-tile schematic fallback: PASS
- Native Canvas offline QA: PASS, eight runtime checks
- GeoJSON export binding and payload generator: PASS

### Interaction

- Capture Studio: PASS, eight presets
- Narrative visual review at 1280 x 720: PASS
- Model Questions: PASS
- Clickable selection intelligence: PASS
- DEP Standards Lens and public disclaimers: PASS
- Console errors/warnings on tested flows: none

## Remaining Manual Review

- Visually review the printable screenshot deck and downloaded CSV/JSON/GeoJSON files in the final presentation environment; the in-app browser does not expose downloaded file contents.
- Re-test external map tiles on the client network because firewall and proxy behavior varies.
- Reconcile thresholds, pay-item rules, retainage, approval workflow, and payment terms before any production or contract use.


---

# RC8.1 Cockpit v1 Integration Report

## Integrated from `Artemis_DEP_Sewer_Utility_Intelligence_Bridge_Cockpit_v1`

Implemented as a surgical RC8.1 patch rather than a rewrite. The added section is `#narCockpit` inside the public narrative page.

### Added features

1. **Cockpit v1 live decision deck**
   - Scenario selector: Best / Base / Worst / Recovery.
   - Ground selector: Soil / Rock.
   - Water-table selector: Dry / Wet.
   - Controls update the existing RC8 application inputs and call the RC8 recalculation pipeline.

2. **Live estimate KPIs**
   - Cost basis.
   - Revenue / SOV value.
   - Construction duration.
   - Planned labor hours.

3. **L/M/C/S/E composition bar**
   - Labor, Material, Consumable, Subcontract, and Equipment are read directly from `E.rows[*].cat`.

4. **Top CMiC-style cost-code table**
   - Ranked activity-cost rows by total value from the active RC8 estimate.

5. **Narrative Monte Carlo strip**
   - Deterministic 2,000-trial P50/P80 risk envelope based on the same 8-item risk-register logic carried by RC8/Cockpit.

6. **Narrative light/dark cockpit toggle**
   - Added `btnNarTheme` for presentation flexibility without changing the main application theme.

### Regression-protection approach

- Existing RC8 geometry, estimate, schedule, actuals, claims, executive-room, GIS, and capture workflows were not replaced.
- New code reads existing globals (`G`, `E`, `PLAN`, `ACTS`) and existing functions (`geometry`, `estimate`, `recalcAll`, `simDate`, `money`) where available.
- External files in the deliverable package are preserved.
- JavaScript syntax was checked by extracting all inline scripts and running `node --check`.

### Output

- `Artemis_DEP_Sewer_Utility_Intelligence_Bridge_RC8_1_Cockpit_Integrated_Public_Demo.html`
- `Artemis_East_Village_Demonstration_Corridor.geojson`
- `Artemis_RC8_1_Cockpit_Integrated_Test_Report.md`
