# GUI - Sandbox

The **Sandbox** tab lets you build arbitrary parametric test sequences without writing code. A test is a list of **steps** executed top-to-bottom, with **loops** overlaid to repeat ranges of steps.

![Sandbox tab](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/sandbox.png)

---

## Steps

Steps are the building blocks of a test. Add them with the buttons at the bottom of the step list, drag to reorder, and click a step to expand its configuration.

### Set
Writes a value to an instrument. The **Value** field accepts a literal number (`3.3`) or a loop variable placeholder (`{v}`, `{freq}`, etc. — see [Sweep loops](#sweep) below).

| Field | Description |
|---|---|
| Instrument | Instrument from the active workbench |
| Channel | Instrument channel (1–4) |
| Parameter | Operation to perform (e.g. Voltage, Current limit) |
| Value | Numeric value or `{varname}` placeholder |
| Settle | Delay after writing before the next step runs (s) |

### Measure
Reads one value from an instrument and records it as a named column in the results table and CSV.

| Parameter | What is measured |
|---|---|
| Voltage (DC) | DC voltage |
| Current | DC current |
| Voltage (AC) | AC RMS voltage |
| Resistance | 2-wire resistance |
| Resistance (4W) | 4-wire (Kelvin) resistance |

### Wait
Fixed delay in seconds.

### Wait for
Polls a measurement until a condition is met before continuing. Useful for thermal soak or waiting for a supply to reach regulation.

| Field | Description |
|---|---|
| Instrument / Channel / Parameter | What to poll |
| Condition | `≥`, `≤`, or `within ±` |
| Target | Value to wait for |
| Tolerance | Used with `within ±` only |
| Poll every | Seconds between readings |
| Timeout | Give up after N seconds (0 = wait forever) |

### Screenshot
Captures a screenshot from the connected scope. *(Not yet saved to disk — coming soon.)*

---

## Loops

Click **+ Loop** to wrap a range of steps in a loop. A loop runs the steps from a chosen start step through a chosen end step repeatedly according to its condition. Multiple loops can overlap to create nested iteration.

### Count
Repeats the step range a fixed number of times.

### Sweep

Iterates the step range across a numeric range, injecting the current value as a named variable into any Set step within the loop.

| Field | Description |
|---|---|
| var | Variable name used in Set step values (e.g. `v`, `freq`) |
| start | First value in the sweep |
| stop | Last value in the sweep |
| steps | Total number of points (minimum 2) |
| log | Use logarithmic spacing instead of linear |

In any **Set** step inside the loop, type `{varname}` in the **Value** field to receive the current sweep point. For example, if the loop variable is `v`, set the value to `{v}`.

#### Nested sweeps

Create two sweep loops that overlap or nest, giving each a **different variable name**. Both values are injected simultaneously, so each Set step can reference whichever variable applies to it.

Example — 2D I–V curve:

```
Steps:
  1. Set PSU voltage  →  value: {vce}
  2. Set PSU current  →  value: {ib}
  3. Wait 50 ms
  4. Measure DMM current  →  label: I_C

Loops:
  Outer sweep: steps 1→4, var=vce, 0→5 V, 11 pts
  Inner sweep: steps 1→4, var=ib,  0→1 mA, 21 pts
```

Total rows = 11 × 21 = 231. Each row records one I_C measurement at a unique (V_CE, I_B) operating point.

### Until / While sensor
Loops until (or while) a measured value on an instrument meets a threshold. Useful for conditioning loops that run until a temperature or voltage stabilises.

---

## Results

Results appear live in the table below the step list as the test runs. Each row is flushed at the end of every complete pass through the loop body (i.e. once per outermost loop iteration). Columns correspond to all **Measure** steps in the sequence.

Results are auto-saved to `./results/sandbox_<timestamp>.csv` and can also be exported with **⬇ Export CSV**.

---

## Save / Load

Use **💾 Save** to export the current test as a JSON file and **📂 Load** to restore it. The JSON stores the step list and all loop definitions and is human-readable for version control.

---

## See also

- [[GUI - Automation]] — ready-made parametric tests (DC sweep, DMM logger, battery capacity, etc.)
- [[GUI - Plot Specific]] — purpose-built transistor characterisation with a live canvas plot
