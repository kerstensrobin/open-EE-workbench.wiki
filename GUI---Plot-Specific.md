# GUI - Plot Specific

The **Plot Specific** tab houses tests that each produce a specific, well-defined plot — the kind of curve you would find in a component datasheet or characterisation report. Unlike the generic Automation tests (which produce configurable data tables), each test here has a fixed, opinionated output: known axis meanings, a live canvas, and a result you can read directly without post-processing.

The intent is that any time a characterisation task has a canonical plot shape — transistor output curves, gain vs frequency, dropout voltage vs load, efficiency map — it gets its own card here rather than being approximated through the general automation framework.

**Currently implemented:** Static Characteristic (IV Curve), Transfer Characteristic, DC Current Gain (h_FE), Collector Saturation Voltage (V_CE(sat)), and On-Resistance (R_DS(on)) — for BJT and FET devices. DC Current Gain, Collector Saturation Voltage, and On-Resistance are still a work in progress.

---

## Device Type — global selector

A **Device Type** bar sits above the sub-tabs and applies to every test below it:

- **FET / BJT** — switches terminal names (Drain/Gate vs Collector/Base), axis labels, and default sweep ranges across all tests.
- **NPN/PNP** (BJT) or **NMOS/PMOS** (FET) — a polarity toggle. Its labels change automatically depending on which device family is selected.

Some tabs are only relevant to one device family and hide themselves accordingly:
- **DC Current Gain** and **Collector Saturation Voltage** are BJT-only (hidden under FET).
- **On-Resistance** is FET-only (hidden under BJT).

### How PNP / PMOS polarity actually works

Bench PSUs are single-quadrant — they can only source 0V and up, never negative voltage. So selecting PNP or PMOS does **not** make the app command negative voltages to the instruments; every field you type is still a positive magnitude, sent to the PSU unchanged. What actually changes for a P-type device is that **you physically reverse the supply leads** on the DUT (swap which terminal the collector/drain supply connects to, and the same for the base/gate supply) before running the test.

On the software side, selecting PNP/PMOS only changes how the result is *plotted*: Static Characteristic and Transfer Characteristic mirror their X/Y values and the curve family's legend into quadrant III, so the chart looks the way a PNP/PMOS datasheet curve normally looks (negative V_CE/V_DS, negative I_C/I_D), even though the instruments only ever handled positive numbers.

DC Current Gain, Collector Saturation Voltage, and On-Resistance are all ratio or magnitude measurements (I_C/I_B, V_CE/I_C, V_DS/I_D) — the sign cancels out of the ratio, so these three always plot first-quadrant regardless of polarity.

---

## Static Characteristic (IV Curve)

![Static Characteristic (IV Curve)](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/staticchar.png)

Sweeps the collector/drain voltage (V_CE or V_DS) across a range while holding base/gate drive at a series of fixed levels. Plots a family of I_C / I_D curves — one per base/gate step.

**Drain / Collector (inner, swept):**

| Field | Description |
|---|---|
| Source | PSU to use for the collector/drain |
| Channel | PSU channel |
| V Start / Stop / Step | Collector/drain voltage sweep range |
| I Limit | Current limit (A) — also sets the Y-axis ceiling on the plot |
| Settle | Time to wait after each voltage step before measuring |

**Gate / Base (outer, stepped):**

| Field | Description |
|---|---|
| Source | PSU to use for the gate/base |
| Channel | PSU channel |
| CC / CV toggle (BJT only) | Constant-current (base current steps) or constant-voltage (V_BE steps) |
| Start / Stop / Step | Gate/base sweep range — in mA when CC mode is active for BJT |
| I Limit / V Compliance | Current limit for CV mode; compliance voltage for CC mode |
| Settle | Time to wait after each gate/base step before the inner sweep begins |

**Current Measurement:**

By default the collector/drain current is read from the PSU's internal ammeter. Set **I Meter** to an external DMM for better accuracy.

### Y-axis scaling

The Y-axis is fixed to **0 – I_limit** during the sweep for a stable display (mirrored to **0 – (−I_limit)** under PNP/PMOS). After the sweep finishes:
- **⊡ Auto** — fits the Y-axis to the actual data range
- **↺ Reset** — returns to the fixed range
- **Scroll** to zoom, **drag** to pan, **double-click** to reset

---

## Transfer Characteristic

![Transfer Characteristic](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/transferchar.png)

Sweeps the gate/base voltage (V_BE or V_GS) at a single fixed collector/drain bias voltage. Plots I_C / I_D vs gate/base voltage — the transistor's transconductance curve.

**Drain / Collector (fixed bias):**

| Field | Description |
|---|---|
| Source / Channel | PSU for the drain/collector |
| I Limit | Drain/collector current limit |
| V_CE / V_DS | Fixed bias voltage to hold during the sweep |
| Settle | Settle time after the bias is applied |

**Gate / Base (inner, swept):**

| Field | Description |
|---|---|
| Source / Channel | PSU for the gate/base |
| I Limit | Gate/base current limit |
| V Start / Stop / Step | Gate/base voltage sweep range |
| Settle | Settle time after each step |

---

## DC Current Gain (h_FE)

*Work in progress.* BJT only.

Drives the base in constant current at a fixed collector-emitter bias, sweeping I_B across a range and measuring the resulting I_C. Plots h_FE = I_C / I_B against the measured I_C (not the swept setpoint).

**Collector — bias (fixed):**

| Field | Description |
|---|---|
| Source / Channel | PSU for the collector |
| I Limit | Collector current limit |
| V_CE | Fixed collector-emitter bias held during the sweep |
| Settle | Settle time after the bias is applied |

**Base — current sweep:**

| Field | Description |
|---|---|
| Source / Channel | PSU for the base |
| V Comp. | Voltage compliance for the base current source |
| I Start / Stop / Step | Base current sweep range (mA) |
| Settle | Settle time after each step |

**Estimated h_FE:** a stat readout between the config card and the chart, updated live as the sweep runs — the arithmetic mean of h_FE across every point collected so far.

**X-axis scale:** a Linear / Log toggle in the chart header. Log matches how datasheets usually plot this curve, since h_FE is characterised over decades of I_C.

---

## Collector Saturation Voltage (V_CE(sat))

*Work in progress.* BJT only.

Forces both collector and base current simultaneously: I_B is derived from I_C at a fixed ratio (the "forced h_FE") and both channels sweep in lockstep, keeping the device in saturation at every point. Measures the resulting V_CE and plots it against I_C.

**Collector — current sweep:**

| Field | Description |
|---|---|
| Source / Channel | PSU for the collector |
| V Comp. | Voltage compliance for the collector current source |
| I_C Start / Stop / Step | Collector current sweep range (mA) |
| Settle | Settle time after each step |

**Base — forced ratio:**

| Field | Description |
|---|---|
| Source / Channel | PSU for the base |
| V Comp. | Voltage compliance for the base current source |
| I_C/I_B Ratio | Forced-h_FE ratio — base current is derived as I_C ÷ this value at every step |
| Settle | Settle time after each step |

**Voltage Measurement:** the resulting V_CE is measured on the collector channel itself. Set **V Meter** to an external DMM/SMU for better accuracy.

**X-axis scale:** shares the same Linear / Log toggle as DC Current Gain.

---

## On-Resistance (R_DS(on))

*Work in progress.* FET only — no static gate current, so V_GS is a fixed bias rather than forced/derived, unlike the BJT tests above.

Sweeps the drain in constant current at a fixed V_GS, measuring the resulting V_DS. Plots R_DS(on) = V_DS / I_D against I_D.

**Drain — current sweep:**

| Field | Description |
|---|---|
| Source / Channel | PSU for the drain |
| V Comp. | Voltage compliance for the drain current source |
| I_D Start / Stop / Step | Drain current sweep range (mA) |
| Settle | Settle time after each step |

**Gate — bias (fixed):**

| Field | Description |
|---|---|
| Source / Channel | PSU for the gate |
| I Limit | Gate current limit |
| V_GS | Fixed gate-source bias held during the sweep |
| Settle | Settle time after the bias is applied |

**Voltage Measurement:** the resulting V_DS is measured on the drain channel itself.

### Threshold Voltage — spot check

A separate one-shot measurement bundled at the bottom of the same tab, **not** part of the R_DS(on) sweep and requiring different DUT wiring: tie the gate directly to the drain (diode-connected) before measuring. It forces a small target I_D (default 1.0 mA, a common datasheet test condition) through the shorted gate+drain node and reads the resulting voltage as V_GS(th).

| Field | Description |
|---|---|
| Source / Channel | PSU for the shorted gate+drain node |
| V Comp. | Voltage compliance for the current source |
| I_D Target | Target current forced through the node (mA) |

Press **Measure V_GS(th)** to run it; the result appears in the stat readout below the button.

---

## Export

- **⬇ PNG** — saves the current canvas as a PNG to `./results/`
- **⬇ CSV** — saves all plotted data points as a CSV to `./results/`

The footer shows the number of curves and total points once a sweep is complete.

---

## Tips

- For BJT base current (CC mode), a step value of **0 mA** correctly leaves the base output off — true zero base current, not a PSU minimum.
- Use a calibrated SMU for gate/base current if you need accurate I_B readback; bench PSUs have significant current measurement error at low currents.
- The Device Type selector updates every tab's terminal names, axis labels, and default parameter values at once — you don't need to reconfigure each test separately after switching FET/BJT.
- Testing a PNP or PMOS part means physically reversing the supply leads on the DUT — the app never commands negative voltage, since most bench PSUs can't output it.
