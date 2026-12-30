# ECO-7.5 · Electrical and controls review R1

30 December 2026 · Derived from REF-5 at dfd4bce, open-door issue of 29 December 2026, drawings S1, 25, recovered 26 (WG-01), 29–30 and 35–36. **Unbuilt and untested. No approval to wire, energise or operate.** REF-5 keeps its original model and 5000 W GEN limit. No firmware, automatic start, grid parallel operation or revised protective settings are supplied.

**Decision.** Investigate 7.5 kW gross only after measuring the 5 kW baseline. Retaining the gasifier and Toyota 4Y is conditional. The existing 32 A common path cannot carry the target even at unity power factor. The alternator winding, GEN behaviour and independent shutdown system remain procurement gates. A different engine alone would leave these constraints in place.

## Review set

- [E1 and E2 on A3](ECO-7.5.pdf) and [editable QElectroTech project with embedded symbols](ECO-7.5.qet). E1 shows energy paths. E2 shows logical dependencies, not safety relay wiring. Each line may represent multiple conductors or a functional interface. Cross-sheet tags refer to the same functions. K2AB represents the K2A and K2B pair.
- [25 channels and proof tests](io.csv), [seven control states](states.csv), [components with manufacturer and seller links](components.csv), [cost assumptions](budget.csv) and [3D reference locations](locations.csv). The terminals and channels are proposed logical IDs. They are not vendor pin numbers.
- [Estonian viewer](https://jaakla.github.io/woodgas-chp-pages/#eco75). Host tags were checked against the REF-5 registry. The 4Y and ECP3 share G1. The two battery meshes form BAT1. The reference battery stop illustrates the isolation question only. No new devices, mounting clearances, cable routes or enclosure fits have been verified in 3D.

## Load cases and limits

For single-phase RMS voltage U and **true** PF, S = P/PF and I = 1000 P/(U PF) for P in kW. The 207 V case is sensitivity at 90% of nominal, not an operating threshold. Confirm real waveform, harmonics and transient current.

| U, V | PF | S at 7.5 kW, kVA | I, A | Interpretation |
|---:|---:|---:|---:|---|
| 230 | 1 | 7.50 | 32.61 | 230 × 32 = 7360 VA maximum on the reference path |
| 230 | 0.95 | 7.89 | 34.32 | Winding and nonlinear duty need confirmation |
| 207 | 0.95 | 7.89 | 38.14 | Limited thermal margin even for a nominal 40 A device |
| 230 | 0.8 | 9.38 | 40.76 | Outside the cited continuous alternator rating |

[Mecc Alte ratings, pp. 22–23](https://www.meccalte.com/downloads/MAU3716_Ratings_Book.pdf#page=22) give the four-lead 230 V 50 Hz ECP3 1L4 C, class H continuous at 40 °C, 8.5 kVA at PF 1 but 7.5 kVA at PF 0.8, or 6.0 kW. Do not interpolate a safe operating envelope. Confirm the as-ordered winding, AVR, step-load and load-rejection performance with the supplier.

At 82% assumed alternator efficiency the shaft must supply 7.5/0.82 = 9.15 kW. At 24.4 Nm³/h and lower heating value 5 MJ/Nm³ the gas delivers 24.4 × 5 / 3.6 = 33.89 kW. Required brake efficiency is 27.0%. The [4Y-E laboratory study](https://www.mdpi.com/1996-1073/14/12/3688) used different fuel and ignition conditions. It cannot certify a distributor 4Y on this wood gas. Measure gas quality, flow, pressure loss, shaft power, exhaust and residual heat before changing duty (WG-09/18/19).

Assume auxiliaries consume 0.5 kW on AC. That leaves 7.0 kW before other loads. At illustrative 94% conversion and zero other demand, 6580 W / 51.2 V = 128.5 A or 149.5 A at 44 V. The 200 A combined project limit for two [RW-F16](https://deye.com/product/rw-f16/) units is an upper bound. Enforce the most restrictive current, temperature, SOC, cable, inverter and live BMS constraint across all charging sources including PV. Loss of one module or communications invalidates the assumed sink.

The [Deye SUN-12/16K-SG01LP1-EU manual, §5.9](https://www.deyeinverter.com/deyeinverter/2026/05/19/rand/5060/%E3%80%90b%E3%80%91manual_sun-12-16k-sg01lp1-eu_20260519_en.pdf) ties the GEN rated-power limit to generator peak shaving. The illustrated 8 kW field is an example. The SUN-16K AC rating and 290 A battery maximum do not establish GEN capability. Obtain confirmation for the actual firmware, power range, source impedance, feedback interface, backfeed prevention and sudden zero acceptance. A software setting cannot provide independent protection.

## Electrical boundaries

1. **E1.** Keep the backup inlet on its original protected branch. Replace and review the entire common path, including S1 and its isolated position proof, M1, both series contactors, terminals and cables. S1 is a candidate manual I–0–II switch. Its rating does not prove isolation, transfer feedback or neutral suitability. Require open transition with both sources isolated and no parallel operation. BACKUP delegates to a separately approved branch. No ECO request is possible there. Verify the common disconnects remain effective in both modes.
2. **Protection.** Determine source fault current and duration, protective conductor continuity, earthing and neutral switching in every source mode. Resolve inverter leakage, RCD type, disconnection time, selectivity, enclosure temperature, inrush and cable derating before specifying QG, QB, QDC or conductor sizes. No breaker-only uprating. Maintain continuous PE. Confirm DC interruption capacity and battery protection independently.
3. **E2.** Independent emergency channels, process permits, speed, voltage, frequency, directional power and sink acceptance veto both K2 devices. A missing permit demands release. Monitor each mirror contact on reset and latch a mismatch. SR1 handles the emergency-stop function only. SAFE1 includes the separately assessed CO, access, ventilation, pressure and thermal functions. OS1 must be independent of ECU1. No safety integrity level is claimed. Electrical disconnection alone does not make hot gas equipment safe. Require independent engine and process shutdown, alarms and residual cooling, including complete supply loss (WG-02/06/07/09).
4. **Supervision.** PLC1 gets seven discrete inputs, three outputs and isolated meter data. Require a verified isolated RS-485 interface and separate output drivers. WD checks a changing heartbeat. Invalid values, lost communications, stale data or a frozen pulse withdraw the request. A deliberate local enable after reset is required. Only OBSERVE can request a test load. Hardware veto always wins. No engine actuator commands are assigned. Validate trigger polarity, ignition driver, speed governor, mixture response and hydrogen bias of LS1 independently.
5. **Supply.** [Schneider LC1D40ABD, p. 3](https://iportal.se.com/Contents/docs/SQD-LC1D40ABD.PDF) gives 19 W pickup and 7.4 W hold at 20 °C per coil. Together these use 1.58 A and 0.62 A at 24 V. PS1 nominal 2.5 A leaves 0.92 A on pickup before SR1, interface losses and derating. PS2 serves monitoring. At 120 W combined and assumed 85% efficiency, 12 V input would draw 11.8 A, rising to 15.7 A at 9 V. Check 12 V AGM reserve, cranking sag, converter transients, fault isolation and DC protection. Q24 on E1 denotes PS2 branch protection upstream of conversion. A shared battery is a common failure. AUX and ECU1 require separately protected supplies. Verify an independent residual-energy strategy.

## Procurement and cost

Prices were checked against the linked product listings on 30 December 2026. Cached catalogue observations may differ from checkout. Verify revision, stock, tax and delivery to Estonia. Each row in components.csv pairs technical evidence with a seller. The €868.55 ex-VAT subtotal covers two contactors, M1, SR1, two converters and PLC1. It uses the seller pages for [M1](https://kwhmeter.nl/products/sdm230-modbus-mid?variant=64323749249401) at €36.78 and [SR1](https://www.caltech.ie/products/pnoz-x3-24vac-24vdc-3n-o-1n-c-1so-774310.html) at €249.65. ECU1 and LS1 are €893.99 including seller tax. F1 lists at €121.46 and S1 at €39.59 with uncertain or conflicting tax information. These groups are deliberately separate.

The **€6,154–13,130 ex-VAT review budget** includes €1,310–3,370 for baseline tests and €4,844–9,760 for proposed instrumentation, controls and integration. This is a conservative gross procurement allowance for the listed scope before credits for reusable REF-5 items. It replaces the earlier screening allowance for this scope. Do not add the two estimates. Unclear tax groups use explicit net planning allowances. Electrician labour uses the [€40/h contract rate](https://eestielektritood.ee/elektritoode-hinnakiri/). Specialist time at €70/h and all unsourced ranges are assumptions. Shipping, any alternator or inverter replacement, gas-path changes, governor development, active mixture control, redesign of process safety and formal approval are excluded. This is not a turnkey quote.

**Release hold.** Obtain quotations and suitability evidence for U1, R1, OS1, WD, SAFE1, isolation, feedback, protection and residual supplies. Verify enclosure conditions against the PLC's dry 0–55 °C range. Resolve the GEN and BMS interfaces, manufacturer ratings, WG-01 terminal schedule and WG-02 conflicting shutdown instructions. Review every row of io.csv with a qualified engineer on an isolated simulator. Cover welded contacts, broken wires, simultaneous faults, loss of all power, full batteries, source reversal, failed cooling and a held reset. No physical tests have been performed.

## Reproduction

Run `make site` from the source repository after setup. With validated REF-5 exports already present, `uv run --locked python tools/eco75.py` checks the schedule and QET links, renders the two functional folios from the embedded symbols and writes the PDF, checks.json and ZIP under build/eco75. The renderer supports this project's orthogonal block layout only. Review changes in QElectroTech and update the controlled PDF alongside its editable source. The calculations and test assertions are design checks only.
