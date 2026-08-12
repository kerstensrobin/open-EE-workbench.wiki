# GUI - Automation

The **Automation** tab provides a set of ready-made parametric tests that work with any combination of supported instruments. Results are auto-saved as CSV to `./results/`.

---

## DC Sweep

![DC Sweep](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/dcsweep.png)

Sweeps one or more PSU channels across a voltage or current range and records measurements at each step.

**Sweep modes:**
- **Single** — one channel swept, measurements at each step
- **Simultaneous** — all channels step together in lockstep
- **Nested** — outer channel(s) step slowly while inner channel sweeps fully at each outer step; produces a 2D or 3D data grid

**Channel modes:**
- **Voltage (CV)** — PSU in constant-voltage mode; set voltage limit and current limit
- **Current (CC)** — PSU in constant-current mode; set current and compliance voltage. Output is cycled off→set→on at each step to ensure a clean CV→CC transition. A step value of 0 A leaves the output off (true 0 current).

**Measurement sources:** PSU internal readback, external DMM, or oscilloscope channel.

---

## PSU Interrupt Transient

![PSU Interrupt Transient](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/psuinterrupt.png)

Captures the transient response of a circuit when the supply voltage is interrupted or stepped.

The outer loop sweeps interrupt duration (or a second voltage level); the inner loop is triggered by time. A scope captures the response waveform; the PSU drives the interrupt sequence.

---

## AC Frequency Sweep

![AC Frequency Sweep](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/acsweep.png)

Steps an AWG/FGen through a frequency range while measuring amplitude at each step with a scope or DMM. Produces a Bode-style amplitude-vs-frequency table.

Parameters: start / stop frequency, steps per decade, settle time, measurement source and channel.

---

## DMM Logger

![DMM Logger](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/dmmlogger.png)

Logs measurements from one or more DMMs and PSU output channels at a fixed interval. Each channel is independently enabled and can be assigned its own measurement mode.

**Channels:** any combination of connected DMMs (VDC, VAC, IDC, IAC, Ω 2W/4W, frequency, capacitance) and PSU output channels (voltage, current, or power). PSU channels are listed per output — a 3-channel PSU appears as three independent rows.

**Timing:**
- **Interval** — time between samples in seconds
- **Duration** — total run time in seconds; tick **∞** to run until manually stopped

**Views:** switch between **Time Series** (live scrolling chart) and **Histogram** (distribution with adjustable bin count). Both can be exported as PNG.

Measurement resolution is automatically matched to the interval: FAST for short intervals, MED for moderate, SLOW (highest accuracy) for long ones — on instruments that support it (e.g. EDU34450A).

Results are saved to `./results/dmm_logger_<timestamp>.csv` and shown live in the results table below the chart.

---

## Battery Capacity

![Battery Capacity](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/batterycapacity.png)

Discharges a battery at a constant current using an electronic load and records voltage, current, power, and accumulated capacity (mAh) at each poll interval. The test stops automatically when the terminal voltage drops to the cutoff threshold or the maximum duration is reached.

**Parameters:**
- **Discharge I** — constant discharge current in amps
- **Cutoff voltage** — terminal voltage at which the test stops (V)
- **Poll interval** — time between measurements in seconds
- **Max duration** — safety time limit in hours

**Output columns:** `ELAPSED_S`, `VOLTAGE_V`, `CURRENT_A`, `POWER_W`, `CAPACITY_MAH`

The live chart shows voltage (left axis, red) and accumulated capacity (right axis, blue) against elapsed time. Results are saved to `./results/battery_capacity_<timestamp>.csv` and can be exported via the **Export CSV** button.

**Requires:** electronic load (role: `load`). Optionally a PSU can be used to pre-charge the battery before the test.

---

## PSU Logger

![PSU Logger](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/psu_logger.png)

Sets PSU channel voltage(s) and logs current draw / power in real time. Each channel row can be left at its existing setpoint (leave V / I lim blank) or driven to a new one before logging starts.

**Actions:**
- **Set** — apply the configured voltage / current-limit setpoints and enable outputs, without logging
- **Run** — start logging on the currently-enabled outputs without changing setpoints
- **Set & Run** — apply setpoints, enable outputs, then log

**Channels:** any combination of connected PSU output channels; each has its own voltage / current-limit fields and a per-channel **chart data** dropdown to pick which of V / I / Power is plotted live. Only checked channels are queried and logged.

**Timing:** Update rate (default 0.5 s) and duration (or **∞** to run until stopped). Actual sample interval is bounded by SCPI round-trip time — two queries per logged channel per iteration — so it can run slower than the requested rate on multi-channel setups.

Tick **Keep output ON after run** to skip the automatic power-off when the test ends.

Power is computed as V × I on the host rather than queried, since not every PSU family exposes a `measure_power` command.

Results are saved to `./results/psu_logger_<timestamp>.csv`.

---

## Output

All tests emit rows in real time to the results table in the GUI. A progress bar shows completion. You can stop a running test at any point; partial results are still saved.

Results are saved as `./results/<test_name>_<timestamp>.csv`. Screenshots (where applicable) are saved as PNG in the same folder.

---

## See also

- [[GUI - Plot Specific]] — purpose-built transistor characterisation with a live canvas plot
- [[GUI - Sandbox]] — build your own parametric test without writing code
