# Getting Started

## 1. Clone and install

```bash
git clone https://github.com/kerstensrobin/open-EE-workbench
cd open-EE-workbench
python install.py
```

`install.py` installs all required Python packages and, on Linux, creates a `.desktop` launcher so the app appears in your application menu.

**Required packages** (installed automatically):
`pyvisa`, `pyvisa-py`, `pyusb`, `pyserial`, `flask`, `flask-socketio`, `pywebview`

**Optional** (prompted during install):
- `zeroconf` — enables mDNS / LAN instrument discovery

---

## 2. Linux: USB permissions

On Linux, USBTMC devices (scopes, AWGs, PSUs over USB) need a udev rule so PyVISA-py can access them without root:

```bash
python core/nachoVisa.py --fix-udev
```

Re-plug your USB instruments after running this. You only need to do it once.

If you run the GUI first and hit permission errors, the scan window has a **Fix udev permissions** button that shows the exact command to run.

---

## 3. Scan your bench

```bash
python core/nachoVisa.py
```

This queries every USB and LAN VISA instrument it can find, identifies them against the [[eewBackbone Reference|eewBackbone]] database, and saves the result as a **workbench file** in `workbenches/`. You name the workbench (e.g. `lab_desk`, `portable_rig`) and it becomes the active workbench used by all scripts and the GUI.

Common options:

```bash
python core/nachoVisa.py --usb-only                # skip LAN scan
python core/nachoVisa.py --host 192.168.1.50       # probe a specific IP
python core/nachoVisa.py --subnet 192.168.1.0/24   # scan a subnet
python core/nachoVisa.py --save my_lab             # save without prompting
python core/nachoVisa.py --debug                   # verbose output
```

You can also scan from the GUI: any tab has a **Scan** button in the nav bar that opens the scan window.

---

## 4. Launch the GUI

```bash
./open-eew                      # Linux / macOS — native PyWebView window
./open-eew --browser            # open in system browser instead
./open-eew gu128desk            # pre-load a named workbench
open-eew.bat                    # Windows
```

Or directly:

```bash
python app.py
python app.py --browser
python app.py --port 5173       # use a different port
```

---

## 5. Switching between workbenches

```bash
python core/nachoVisa.py --set-active my_other_lab
```

Or use the workbench selector dropdown in the GUI nav bar.

---

## Next steps

- [[Workbench and Instruments]] — understand workbench files and instrument roles
- [[Automation Tests]] — run parametric sweeps
- [[Plot Specific]] — BJT / FET characterisation
- [[Sandbox]] — build your own tests
