# Thrust Meter

Dashboard for the Thrust Meter ESP32 thrust stand, for benchmarking drone motor and propeller combinations. It works with both the **BLDC** and the **Coreless** stand, and detects which one is connected.

It comes in two forms with the same features:

- **Windows app**: installer or portable exe
- **Chrome / Edge extension**: runs in the browser on Windows, macOS or Linux

## Download

Get the files from the **[latest release](https://github.com/DronaAviation/Thrustmeter-Releases/releases/latest)**:

| File | What it is |
|---|---|
| `ThrustMeter-Setup.exe` | Windows installer: lets you choose the install folder, adds Start menu and desktop shortcuts |
| `ThrustMeter-Portable.exe` | Windows app that runs without installing |
| `ThrustMeter-Extension.zip` | Chrome / Edge extension |

## Install

### Windows app

Windows 10 or 11, 64-bit. Run the Setup or the Portable exe.

The app is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Click **More info** and then **Run anyway**.

### Chrome / Edge extension

1. Unzip `ThrustMeter-Extension.zip` somewhere you will keep it. The browser loads the extension from that folder, so don't delete it afterwards.
2. Open `chrome://extensions` (or `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and pick the unzipped `ThrustMeter-Extension` folder.
4. Click the Thrust Meter icon in the toolbar to open the dashboard. To keep the icon visible, click the puzzle-piece icon and pin Thrust Meter.

To update, replace the folder's contents with the new version and click **Reload** on the extension.

## Use

1. Plug the thrust stand into USB.
2. Click **Connect USB** and pick the stand's serial port. The badge shows which stand was detected (**BLDC** or **Coreless**).
3. Live readings and the chart start straight away.

**WiFi (BLDC only):** join the stand's `ThrustMeter` WiFi network, click **WiFi** and confirm the address (`ws://thrustmeter.local:81`, or the IP shown on the stand's display).

**Tare & calibration:** with the motor stopped and the load cell empty, press **Tare**. To calibrate, put a known weight on the load cell, enter it in grams and press **Calibrate**. The result is saved on the stand. On BLDC stands you can also view and edit the stored settings.

**Manual throttle:** arm the stand's kill switch, tick **Enable**, then drag the slider. **Release** hands control back to the throttle knob.

**Recording:** record a run with motor and propeller details, compare saved runs on one chart, and export them to CSV or JSON. Saved runs stay on this computer.

## Features

- Live thrust, current, voltage, power, RPM and throttle
- Manual throttle
- Tare and calibration of the load cell and current sensor
- Run recording, comparison and CSV / JSON export
- Works offline, no account or internet needed

## Safety

- Tare and load-cell calibration refuse to run while the motor is spinning.
- Closing the Windows app, or disconnecting, switches manual throttle off first.
- Always keep clear of the propeller and use the stand's hardware kill switch.

## Notes

- Tare & calibration on Coreless stands needs the latest Coreless firmware. With older firmware the dashboard shows "No reply from the board. Is the latest firmware flashed?"
- This repository holds the downloads only.
