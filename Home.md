# open-EE-workbench Wiki

A non-proprietary, cross-compatible VISA toolset for automating the modern electronic engineering workbench.

Built on PyVISA and PyVISA-py with SCPI dialect coverage across 69 instrument families from 15 vendors — Keysight, Rigol, Rohde & Schwarz, Tektronix, Siglent, Agilent, and more.

---

## Setup

### 1. Download and install

Download the repository (green **Code** button → **Download ZIP**, then unzip) or clone it:

```bash
git clone https://github.com/kerstensrobin/open-EE-workbench
```

Then run the installer for your system — it's the only install file in the folder:

| | |
|---|---|
| **Windows** | Double-click **`install-windows.bat`** and click **Install** in the window that opens. No Python yet? It offers to install it for you (via `winget`). |
| **Mac / Linux** | In a terminal, in the project folder: **`bash install-linux-mac.sh`** |

The installer creates a virtual environment (`.venv/`) with all required Python packages, and writes the start file for your system into the project folder: **`open-eew.bat`** on Windows, **`open-eew`** on Mac / Linux. On Windows it also offers to install the USB instrument driver (see [[Windows USB Setup]]); on Linux it can add the app to your application menu.

When the Windows installer finishes, click **Start open-EE-workbench** — from then on, double-click `open-eew.bat`.

**Required packages** (installed automatically):
`pyvisa`, `pyvisa-py`, `pyusb`, `pyserial`, `flask`, `flask-socketio`, `pywebview`

**Optional** (prompted during install):
- `zeroconf` — enables mDNS / LAN instrument discovery

### 2. Linux: USB permissions

On Linux, USBTMC devices (scopes, AWGs, PSUs over USB) need a udev rule so PyVISA-py can access them without root:

```bash
python src/core/nachoVisa.py --fix-udev
```

Re-plug your USB instruments after running this. You only need to do it once.

If you run the GUI first and hit permission errors, the scan window has a **Fix udev permissions** button that shows the exact command to run.

### 2b. Windows: USB instrument not found?

Windows normally needs no setup at all — see [[Windows USB Setup]] if a scan finds no USB instruments. If you run the GUI first, the scan window links straight to that page.

### 3. Scan your bench

```bash
python src/core/nachoVisa.py
```

This queries every USB and LAN VISA instrument it can find, identifies them against the [[eewBackbone]] database, and saves the result as a **workbench file** in `src/workbenches/`. You name the workbench (e.g. `lab_desk`, `portable_rig`) and it becomes the active workbench used by all scripts and the GUI.

Common options:

```bash
python src/core/nachoVisa.py --usb-only                # skip LAN scan
python src/core/nachoVisa.py --host 192.168.1.50       # probe a specific IP
python src/core/nachoVisa.py --subnet 192.168.1.0/24   # scan a subnet
python src/core/nachoVisa.py --save my_lab             # save without prompting
python src/core/nachoVisa.py --debug                   # verbose output
```

You can also scan from the GUI: any tab has a **Scan** button in the nav bar that opens the scan window.

![Instrument scan window](https://github.com/kerstensrobin/open-EE-workbench/raw/main/screenshots/scan.png)

### 4. Launch the GUI

```bash
./open-eew                      # Linux / macOS — native PyWebView window
./open-eew --browser            # open in system browser instead
./open-eew gu128desk            # pre-load a named workbench
open-eew.bat                    # Windows (double-click)
```

On Windows the app runs without a console window; its output goes to `results/open-eew.log`. The app shuts itself down about 30 seconds after its last window is closed. If the window says the backend has stopped, start `open-eew.bat` again.

Or directly, with the virtual environment's Python (`.venv\Scripts\python.exe` on Windows, `.venv/bin/python` elsewhere):

```bash
python src/app.py
python src/app.py --browser
python src/app.py --port 5173       # use a different port
```

### 5. Switch workbenches

```bash
python src/core/nachoVisa.py --set-active my_other_lab
```

Or use the workbench selector dropdown in the GUI nav bar.

---

## Pages

| Page | Contents |
|---|---|
| [[eewBackbone]] | SCPI command database: structure, inheritance, adding new instruments |
| [[Workbench and Instruments]] | Workbench files, instrument roles, GUI workbench tab, manual assignment |
| [[CLI]] | nachoVisa.py, setWorkbench.py, and standalone scripts |
| [[Windows USB Setup]] | Why Windows usually needs no setup, and the Zadig fix for the rare case that does |
| [[GUI - Automation]] | Built-in parametric tests: DC sweep, PSU interrupt, AC sweep, DMM logger |
| [[GUI - Plot Specific]] | Datasheet-style plots with live canvas — IV Curve, Transfer Characteristic, DC Current Gain, Saturation Voltage, On-Resistance |
| [[GUI - Sandbox]] | Build custom tests with the column-based pipeline editor |
| [[About Testing]] | Engineering context for every test: what it measures and when to use it |
