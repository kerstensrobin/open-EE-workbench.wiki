# Windows USB Setup

Unlike Linux, Windows normally needs **no setup at all** for USB instruments. This page covers the one case where it does, and how to fix it.

---

## Why Windows is usually fine out of the box

PyVISA automatically prefers a system VISA implementation (NI-VISA, Keysight IO Libraries, Rigol Ultra Sigma, R&S VISA, ...) if one is installed, since that talks to whatever driver is already bound to your instrument. If you already use any vendor's own software with your instruments, this covers you with zero extra steps.

If no system VISA implementation is installed, the installer (`install-windows.bat`) bundles a `libusb-1.0.dll` so the pure-Python `pyvisa-py` backend can talk to instruments directly. This works for any instrument whose USB interface isn't already claimed by another driver — which is most of them.

## When you actually need to do something

If a scan finds no USB instruments, and you don't have any vendor VISA software installed, the likely cause is that Windows' in-box USBTMC class driver has already claimed the instrument's USB interface. `pyvisa-py`'s USB backend can't share that — it needs the interface bound to WinUSB instead. Note that connecting your instruments using LAN bypasses this issue altogether.

This is a **one-time step per instrument**, not something you redo on every reconnect.

### Fixing it with Zadig

1. Find the instrument's VID:PID. Run:
   ```bash
   python src/core/nachoVisa.py --usb-only
   ```
   This lists connected USB devices, flagging which are USBTMC-class.
2. Download and run [Zadig](https://zadig.akeo.ie/) **as Administrator**.
3. In Zadig: **Options → List All Devices** (USBTMC-class devices are hidden by Zadig's default filter).
4. Select the instrument from the dropdown — match it by name, or by the VID:PID from step 1.
5. Choose **WinUSB** as the target driver, then click **Replace Driver**.
6. Unplug and replug the instrument, then re-scan.

### Things worth knowing before you do this

- This only touches whatever device you select in Zadig's dropdown — it's not a system-wide change. Still, double check you've picked the right entry before replacing its driver.
- If you also use the instrument's vendor software (an oscilloscope app, NI tools, etc.), that software will likely stop working with it afterwards, since it expects its own driver. To revert: Device Manager → right-click the device → **Uninstall device** (check "delete the driver"), then replug so Windows reinstalls the original driver.
- If you have *any* vendor VISA suite installed already, you almost certainly don't need any of this — check that first.

---

See [[CLI]] for the full `nachoVisa.py` reference, including `--usb-only` and `--debug`.
