<div align="center">

# QotShare

**English (current) · العربية: [README.ar.md](README.ar.md)**

**Offline, ad-free, peer-to-peer file & app transfer for Android**

Move photos, videos, folders, APKs, installed apps — and even `Android/data` & `Android/obb` data — directly between two Android phones over a local network. No internet. No cloud. No servers. No ads.

![Version](https://img.shields.io/badge/version-1.0.2-0D9488?style=flat-square)
![Platform](https://img.shields.io/badge/Android-11%2B%20(API%2030)-1E293B?style=flat-square)
![Pairing Engine](https://img.shields.io/badge/Pairing%20Engine-Wireless%20Debugging-2563EB?style=flat-square)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20العربية-0D9488?style=flat-square)

![QotShare — Offline Peer-to-Peer Android Transfer](docs/images/how-it-works.png)

</div>

> **Note:** This app was previously known as **CatShare** and has been renamed to **QotShare** to avoid name conflicts with other apps. Some internal components, paths, or package names may still reference `CatShare` during the transition.

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [How It Works](#how-it-works)
  - [Sending Files](#sending-files)
  - [Receiving Files](#receiving-files)
  - [Pause, Resume & Reconnect](#pause-resume--reconnect)
- [Connection Methods](#connection-methods)
- [First Launch & Permissions](#first-launch--permissions)
- [Enabling the Pairing Engine (Android 11+)](#enabling-the-pairing-engine-android-11)
  - [Brand-Specific Developer Options Steps](#brand-specific-developer-options-steps)
  - [Pairing Step by Step](#pairing-step-by-step)
  - [Engine States & Buttons](#engine-states--buttons)
  - [Important: After Reboot or Wi-Fi Change](#important-after-reboot-or-wi-fi-change)
- [Transferring Apps with Data (`Android/data` & `OBB`)](#transferring-apps-with-data-androiddata--obb)
- [Settings & Built-in Tools](#settings--built-in-tools)
- [Troubleshooting](#troubleshooting)
- [Privacy & Local Security](#privacy--local-security)

---

## Features

- **100% Offline & Direct** — Devices communicate over a local Hotspot or Wi-Fi Direct connection. Files never touch an external server.
- **Zero Ads & Ultra-Lightweight** — ~600 KB signed APK with no tracking SDKs or bloated libraries.
- **Send Anything** — Photos, videos, audio, documents, entire folders (up to 50,000 files per queue), APK files, and installed apps.
- **App Data & OBB Transfer (Android 11+)** — Optional local **Pairing Engine** via Wireless Debugging reads and writes protected `Android/data` and `Android/obb` folders without root.
- **Engine-Powered File Browser** — Browse protected folders and save copies to Downloads when the Pairing Engine is running.
- **QR, Link, or Nearby Radar** — Connect by scanning a QR code, pasting a `qotshare://` link / IP, or tapping a discovered nearby device.
- **Pause, Resume & Auto-Reconnect** — Pause transfers anytime or scan a fresh QR code to continue if the connection drops mid-transfer.
- **Share QotShare Offline** — Built-in offline download hotspot lets another phone install QotShare with no internet required.
- **Bilingual UI & Themes** — Instant switching between **English** and **Arabic**, with Light, Dark, and Follow-system themes.
- **Built-in Logs & Cleanup** — Transfer History, exportable TXT Transfer Log for debugging, and Temporary Files cleaner.

---

## Requirements

| Use Case | Requirement |
|---|---|
| **Standard File & App Transfer** | Android 11 (API 30) or later on **both** devices, with QotShare installed |
| **Pairing Engine (`Android/data` & `OBB`)** | Developer Options, Wireless Debugging, active Wi-Fi connection, Notification permission, and VPN turned off |

---

## How It Works

### Sending Files

1. Open QotShare and tap **Send** — or pick a category (**Apps**, **APK**, **Photos**, **Videos**, **Audio**, **Files**).
2. Search, sort (**Newest**, **By name**, **By size**), or use **Select all** / **Clear all**.
3. Tap **Send**.
4. Connect to the receiver using any of three methods:
   - **Scan QR** — Point the camera at the receiver's QR code (flashlight toggle available).
   - **Nearby devices** — Tap the receiver directly from the radar list (`Searching for nearby devices...`).
   - **Paste link / IP** — Paste the `qotshare://` link or IP into `"Or paste the connection link / IP here..."` and tap **Connect**.
5. Once connected, wait for the receiver to accept the transfer.

> **Sharing from another app:** Sending files to QotShare via Android's Share sheet jumps straight to `"Preparing the files for sending..."`.

### Receiving Files

1. Tap **Receive** on the home screen.
2. QotShare starts a temporary local network and displays:
   - A large **QR code**
   - The **network name** and **password** (for manual Wi-Fi connection if needed)
   - **Copy link** and **Share the code** buttons
3. Keep the screen open while the sender scans the code.
4. Accept the incoming transfer prompt.
5. Files are saved to the folder configured in **Settings → Transfer settings → Where received files are saved** (default: `Download/QotShare`).

> Leaving the receiving screen prompts **"Leave the receiving session?"** — choose **Stay** to keep the session open or **Confirm cancel** to close it.

### Pause, Resume & Reconnect

- Use **Pause** / **Resume** on the transfer screen or directly from the persistent notification (**Pause** / **Cancel**).
- If the connection drops mid-transfer, **don't start over**:
  - The receiver generates a fresh QR code showing progress `(X%)`.
  - On the sender, tap **Photograph QR to reconnect** and scan the new code to continue from where it stopped.
- After completion, if APKs or app data were transferred, tap **Install** or **Install and place the files**.

---

## Connection Methods

Change this anytime under **Settings → Transfer settings → Connection method**:

| Option | Behavior | When to Use |
|---|---|---|
| **Automatic** *(default)* | Selects the best method based on both devices' capabilities | Recommended for everyday use |
| **Hotspot** *(recommended)* | Creates a standard local hotspot compatible with all Android devices | Most stable; resumes cleanly if dropped; best fallback if Wi-Fi Direct fails |
| **Wi-Fi Direct** *(unstable)* | Direct peer-to-peer Wi-Fi link without a hotspot | Optional when you want a direct connection without hotspot; may need a retry if dropped |

---

## First Launch & Permissions

On first launch, QotShare groups permissions into **Essential** and **Optional**. You can review or change any permission later from **Settings → Permissions → App permissions**.

![How to Allow Android Special Permissions](docs/images/special-permissions.png)

### Essential Permissions (4)

| Permission | Why It's Needed |
|---|---|
| **Files and media access** | Browse and send photos, videos, audio, folders, and files; save received files |
| **Nearby devices and location** | Required by Android for nearby discovery and Wi-Fi Direct (`NEARBY_WIFI_DEVICES` with `neverForLocation` on Android 13+) |
| **Camera** | Scan QR codes (marked *not required* in manifest — devices without a camera can use the radar list or paste a link) |
| **Notifications** | Show transfer progress/speed controls and display the **6-digit Pairing Engine code** input notification |

### Optional Permissions (2)

| Permission | Why It's Needed |
|---|---|
| **Modify system settings** | Allow QotShare to start a hotspot automatically when needed |
| **Install apps** | Open Android's official installer when you tap **Install** on a received APK (no silent installation) |

### Special System Settings Screens (3)

These three permissions don't show a standard popup — Android opens a dedicated Settings screen where you toggle access manually:

1. **All files access** (`MANAGE_EXTERNAL_STORAGE`) — Required on Android 11+ to browse arbitrary folders and non-media files.
2. **Modify system settings** (`WRITE_SETTINGS`) — Enables automatic hotspot control.
3. **Install unknown apps** (`REQUEST_INSTALL_PACKAGES`) — Lets QotShare launch the system installer for received APKs.

> **Why "All files access" isn't enough for app data:** On Android 11+, Google blocks *all* ordinary apps from reading `Android/data` and `Android/obb`, even with `MANAGE_EXTERNAL_STORAGE`. That is why the **Pairing Engine** exists.

---

## Enabling the Pairing Engine (Android 11+)

The **Pairing Engine** is a local helper process running under Android's `shell` privilege (`uid 2000`) via Wireless Debugging. It listens strictly on `127.0.0.1` (localhost) on a dynamic port and never exposes anything to the internet.

> **⚠️ Critical:** The Pairing Engine must be **running on BOTH devices** — on the **sender** to read `Android/data` & `Android/obb`, and on the **receiver** to write them into place.

![How to Enable Developer Options](docs/images/enable-developer-options.png)

### Brand-Specific Developer Options Steps

If Developer Options aren't enabled yet, tap **Pair** and QotShare will guide you to **About phone**. Tap the build/version entry **7 times**:

| Device Brand | Path |
|---|---|
| **Samsung** | Settings → About phone → Software information → tap **Build number** 7× |
| **Xiaomi / HyperOS** | Settings → About phone → tap **System version** 7× |
| **OPPO / Realme** | Settings → About device → Version → tap **Build number** 7× |
| **Vivo / iQOO** | Settings → About phone → Software information → tap **Build number** 7× |
| **Other / Stock Android** | Settings → About phone → tap **Build number** 7× |

### Pairing Step by Step

![How to Pair via Wireless Debugging](docs/images/wireless-debugging-pairing.png)

1. Make sure you are **connected to a Wi-Fi network**, **VPN is OFF**, and **Notifications** permission is granted for QotShare.
2. Open **QotShare → Settings → Advanced settings** and toggle the switch **ON**.
3. On the **Pairing engine** card, tap **Pair**.
4. QotShare opens **Wireless debugging** settings. Toggle **Wireless debugging** **ON**.
5. Tap **"Pair device with pairing code"** (leave that dialog open so the 6-digit code is visible).
6. Pull down your notification shade:
   - First you'll see: `QotShare — Searching for the pairing service`.
   - When found, it updates to: **Enter the pairing code**.
7. Tap **Enter pairing code** in the notification and type the **6 digits** shown on screen.
8. Once paired, you'll receive **"Paired successfully"**.
9. **Return to QotShare Settings and tap `Start` manually.**
   - When verified, the card shows **Pairing engine ready** with *"Congratulations! The pairing engine is ready"*.

![QotShare Settings: Enable and Start Pairing Engine](docs/images/start-pairing-engine.png)

### Engine States & Buttons

| Card State | Meaning | Available Buttons |
|---|---|---|
| **Not paired** | No active wireless debugging pairing | **Pair** *(Start is disabled)* |
| **Paired** | Paired, but helper process is not running | **Re-pair** · **Start** |
| **Pairing engine ready** | Helper process is live and verified | **Re-pair** · **Stop** |

- **Start** is always **manual** — QotShare never launches the engine automatically.
- **Stop** shuts down the helper and disables auto-revival until you start it again.
- **Re-pair** refreshes pairing if the key was invalidated or the pairing code changed.

### Important: After Reboot or Wi-Fi Change

- **Every phone reboot cancels wireless debugging pairing.** Android shuts down Wireless Debugging and invalidates the saved pairing key.
- **Switching Wi-Fi networks or losing Wi-Fi** can also disrupt the local ADB endpoint.
- After either event, open **Settings → Advanced settings → Re-pair**, enter the new 6-digit code, and tap **Start**.

---

## Transferring Apps with Data (`Android/data` & `OBB`)

1. Enable **Advanced settings** and start the **Pairing Engine** on **both** phones.
2. Turn on **Advanced app data transfer** under **Settings → Advanced settings**.
3. Select the app from the **Apps** tab and send it normally.
4. On the receiving phone:
   - If **Advanced app data transfer** is **ON**, QotShare verifies the package name and version, then places the data files automatically.
   - If it is **OFF**, the files are stored safely as a package inside **Placing app files** so you can place them later once the engine is running.
5. **The APK is never installed silently.** After the transfer completes, tap **Install** inside QotShare and confirm Android's standard installation prompt.

> **Browsing protected folders directly:** With the Pairing Engine running, open the **Files** tab and toggle **Enable browsing with the engine's privilege** to view `Android/data` and copy files to Downloads.

---

## Settings & Built-in Tools

| Feature | Location | What It Does |
|---|---|---|
| **Connection method** | Settings → Transfer settings | Automatic, Hotspot *(recommended)*, or Wi-Fi Direct *(unstable)* |
| **Save location** | Settings → Transfer settings | Choose destination folder (default: `Download/QotShare`) |
| **Vibrate on receipt** | Settings → Notifications | Vibrates when a receive completes |
| **Progress notification** | Settings → Notifications | Persistent notification with %, speed, **Pause** and **Cancel** |
| **Complete notification** | Settings → Notifications | Alerts when a transfer ends in the background |
| **Transfer history** | Top-left button on Home | 4 tabs: **Sent**, **Received**, **In progress**, **Failed** + **Clear** |
| **Transfer log** | Side menu → Transfer log | Technical log (off by default). Enable, **Export TXT**, **Copy**, or **Clear** when reporting bugs |
| **Temporary files** | Settings / Side menu | View & clean unused staging items (**Outgoing files**, **App files**, **APK**). Active/paused transfers stay protected |
| **Share the app** | Side menu → Share the app | Starts a temporary hotspot + offline download page so another phone can get QotShare *(tip: turn off mobile data on the joining phone)* |
| **Theme & Language** | Side menu | Light / Dark / Follow system · English / العربية (applies instantly) |

---

## Troubleshooting

| Message | Cause | Fix |
|---|---|---|
| `Please turn the VPN off before continuing` | Active VPN blocks local LAN/ADB discovery | Disconnect your VPN and retry |
| `⚠️ Notification permission is required` | Notifications disabled | Enable Notifications so the 6-digit pairing code prompt can appear |
| `⚠️ The code is incorrect` | Expired or mistyped pairing digits | Re-enter the fresh 6 digits from Wireless Debugging |
| `No trusted local ADB port was found` | Pairing exists, but ADB endpoint isn't verified | Verify Wi-Fi + Wireless Debugging are on, then **Re-pair** |
| `Could not stop the old QotShare engine safely` | Previous helper process is holding the lock | Restart the phone, re-pair, and tap **Start** |
| `The Wi-Fi dropped at X% — photograph the new QR` | Connection lost mid-transfer | Scan the fresh QR code on the receiver to resume |
| `Could not add the receiver's network on this version` | OS restricts auto-joining hotspots | Manually connect to the network name & password shown on the receiver screen |
| `Alert: the connection is on the 2.4GHz band` | Slower 2.4 GHz link for large files | Normal; switch to 5 GHz if available for higher speed |
| `X app data files were skipped` | Protected files inaccessible without engine | Start the Pairing Engine and inspect the **Transfer log** |
| `Install the matching APK copy first` | Installed app version differs from data pack | Install the exact APK version included in the package |

> **Need to report an issue?** Open **Side menu → Transfer log**, tap **Enable**, reproduce the problem, then tap **Export TXT** and attach the file to your GitHub issue.

---

## Privacy & Local Security

- **No internet transfers:** `INTERNET` is used strictly for local peer-to-peer sockets and loopback (`127.0.0.1`) communication with the local Pairing Engine.
- **No servers, no accounts, no ads:** Transfers happen directly between your two devices.
- **Location permission:** Requested only because Android requires it for Wi-Fi Direct and local hotspot discovery — never used for tracking.
- **Manual consent:** Every incoming transfer requires receiver approval, every APK install goes through Android's official installer, and the Pairing Engine always starts manually.
- **Package verification:** Before placing app data, QotShare validates package name, version number, and signing certificate to prevent mismatching data across apps.

---

<div align="center">

**QotShare v1.0.2** · Android 11+ (API 30) · Offline Peer-to-Peer Transfer

</div>
