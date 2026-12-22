# RowFi Releases

RowFi turns your Concept2 RowErg into a row on real water: connect your monitor, and a sculler on the course rows at your pace, stroke for stroke. More at [rowfi.app](https://www.rowfi.app).

This repository holds desktop test builds of **RowFi** (Windows and macOS) and Android APK releases of **RowFi Bridge** (the companion app for PM3 and PM4 monitors). On Android, RowFi itself is on the [Google Play Store](https://play.google.com/store/apps/details?id=app.rowfi).

## Download

| App | Platform | File |
|---|---|---|
| **RowFi** | Windows 10 or 11, 64-bit | [RowFi-windows.zip](https://github.com/JasperQ/rowfi-releases/releases/latest/download/RowFi-windows.zip) |
| **RowFi** | macOS 13+ (Apple Silicon) or 11+ (Intel) | [RowFi-macos.zip](https://github.com/JasperQ/rowfi-releases/releases/latest/download/RowFi-macos.zip) |
| **RowFi Bridge** | Android 8.0 or newer | [RowFi-Bridge-0.0.2.apk](https://github.com/JasperQ/rowfi-releases/releases/download/bridge-v0.0.2/RowFi-Bridge-0.0.2.apk) |

Older versions and what changed are under [Releases](https://github.com/JasperQ/rowfi-releases/releases).

---

## RowFi for Windows and macOS

You need a computer with Bluetooth (4.0 or later) to connect the PM5 (or RowFi Bridge for a PM3/PM4). Without one, you can still try RowFi with **Row with the simulator** on the Connect screen: Space starts and stops the rowing, and the arrow keys set the pace and the stroke rate.

### Install on Windows

1. Unzip the download. Keep `RowFi.exe` and `libgdble.windows.x86_64.dll` together in the `RowFi` folder: the DLL is the Bluetooth connection.
2. Double-click `RowFi.exe`.
3. These builds aren't code-signed yet, so Windows may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**. Your browser may also warn that the file isn't commonly downloaded; choose **Keep**.

### Install on macOS

1. Unzip the download and drag **RowFi** into **Applications**.
2. These builds aren't notarised by Apple yet, so macOS blocks the first launch. Open RowFi once, close the warning, then go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to RowFi.
3. If macOS says RowFi **"is damaged and can't be opened"**, it isn't: that's how macOS treats an unnotarised download. Open **Terminal** and run:

   ```
   xattr -cr /Applications/RowFi.app
   ```

   Then open RowFi again.
4. When RowFi asks to use Bluetooth, click **Allow**: it needs Bluetooth to find your PM5.

### Connect your PM5

Wake your PM5 (press any button) and set it to connect. RowFi finds it on the Connect screen. Take a stroke to leave the landing stage.

### Graphics

RowFi picks High quality on a computer. If it stutters, for example on a laptop without a separate graphics card, choose **Quality: Medium** or **Quality: Low** in Settings.

---

## RowFi Bridge for Android

Use an Android phone (an old spare phone works fine) to connect a Concept2 **PM3, PM4 or PM5** over USB and pass your strokes on to RowFi on an iPad, iPhone, Mac or PC over Bluetooth. Full guide at [rowfi.app/rowfi-bridge](https://www.rowfi.app/rowfi-bridge/).

RowFi Bridge is free, needs no account and collects no data ([Privacy](https://www.rowfi.app/privacy/#rowfi-bridge)). Rowing directly on an Android tablet? You don't need the bridge — RowFi for Android reads a PM3 or PM4 straight over USB.

### Install the APK

1. Download [RowFi-Bridge-0.0.2.apk](https://github.com/JasperQ/rowfi-releases/releases/download/bridge-v0.0.2/RowFi-Bridge-0.0.2.apk) on your Android phone (Android 8.0 or newer, with USB OTG and Bluetooth LE).
2. Open the APK and allow installing from your browser or file manager if Android asks.
3. Open **RowFi Bridge** and allow **Nearby devices** (Bluetooth) and notifications.

### Use the bridge

1. Plug your PM3, PM4 or PM5 into the phone with a USB-C to USB-B cable (or a USB-C OTG adapter and printer cable). Some phones keep USB OTG off in system settings until you switch it on.
2. RowFi Bridge opens when the monitor is plugged in. Tap **Start Bridge**.
3. Open RowFi on your iPad, iPhone, Mac or PC and pick your bridge from the list. You can give it a custom name in Settings, such as *"Jasper's PM3"*.
4. Lock the phone and row — the bridge keeps running in the background with a live notification and a Stop button.

---

## Links & feedback

- Website: [rowfi.app](https://www.rowfi.app)
- RowFi Bridge guide: [rowfi.app/rowfi-bridge](https://www.rowfi.app/rowfi-bridge/)
- Privacy policy: [rowfi.app/privacy](https://www.rowfi.app/privacy/)
- Support & Google Play closed testing: [rowfi.app/contribute](https://www.rowfi.app/contribute/)

Found a bug, or something that doesn't feel right on the water? Mail [hello@rowfi.app](mailto:hello@rowfi.app) with your device, your operating system and what happened.
