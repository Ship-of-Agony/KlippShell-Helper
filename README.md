<div align="center">

# KlippShell Helper Suite 2.0 – ADB Manager

A modern, multi-language Windows desktop companion (GUI + Batch backend) designed to set up, manage, and unlock system features for **[KlippShell4Creality](https://github.com/Ship-of-Agony/KlippShell4Creality)** on **Android TV, Google TV, Fire TV, smartphones, and tablets** via ADB.

Part of the **[KlippShell4Creality Project](https://github.com/Ship-of-Agony/KlippShell4Creality)** by **Ship of Agony LABs**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

<br>

<img src="assets/Screenshot.png" alt="KlippShell Helper Screenshot" width="780">

</div>

<br>

> [!TIP]
> **Missing Progress Bar in KlippShell4Creality?**  
> Add the `[gcode_macro M73]` configuration to the bottom of your `printer.cfg` file so the generic Benchy preview model is replaced by your currently printing file.  
> 📥 **Download ready-to-use macro:** [gcode_macro.M73.txt](https://github.com/Ship-of-Agony/KlippShell-Helper/releases/download/2.0.0.0/gcode_macro.M73.txt)

---

## 🚀 Features

KlippShell Helper Suite 2.0 replaces manual console commands with a guided graphical interface and automated network tools:

- **1-Click System Permissions (ADB):** Grant or revoke all essential permissions individually or in one click:
  - **All Files Storage Access (`MANAGE_EXTERNAL_STORAGE`):** Enables full read/write access on Android 11+ for `/sdcard/Download/KlippShell/`.
  - **Native PiP (`PICTURE_IN_PICTURE`):** Allows compact floating video playback on top of other apps.
  - **TV Overlay (`SYSTEM_ALERT_WINDOW`):** Enables floating OSD status boxes and banners.
  - **Self-Update (`REQUEST_INSTALL_PACKAGES`):** Allows seamless in-app OTA updates.
  - **Doze Whitelist (`deviceidle whitelist`):** Prevents Android from killing the background monitoring service in standby.
  - **Notifications (`POST_NOTIFICATIONS`) & TV Home Screen Channels:** Grants notification rights and initializes Android TV / Projectivy home screen channels.
- **Guided Setup Wizard & LAN Scanner:**
  - Automatically scans your local Wi-Fi/LAN for 3D printers (ports `4408` / `7125`) and Android devices (ADB, mDNS Wireless Debugging on Android 11+, port `5555`, and Android TV/Cast).
  - Supports **Android 11+ Wireless Pairing** (pairing port + 6-digit PIN) and automatically switches connections to **Port `5555`** (with an optional toggle to keep custom ports).
  - Groups 3D printers with one or more devices (e.g., Living Room TV + Smartphone) or allows direct device access without a printer.
- **Backup Presets & Master Preset Manager:**
  - Configure language, theme, direct start, individual sound & pop-up alerts, screensaver timeout/dimming, companion role (Master/Remote), OSD style/position, default view, and camera aspect ratio.
  - Push backups directly to `/sdcard/Download/KlippShell/`, pull existing `.json` backups from your device into the preset editor, or create reusable **Master Presets** for multiple devices.
- **App Control, Sideload & Built-in ADB Terminal:**
  - Install or update **KlippShell4Creality** directly from GitHub Releases or local `.apk` files, sideload TV tools (Projectivy Launcher, TV Bro), freeze/unfreeze or back up installed apps, capture screenshots, and run commands in the integrated ADB terminal with a built-in command library and detachable live log window.

---

## 📦 Downloads & Installation

In the **Releases** section, you will find two ways to run this tool:

### Option A: All-in-One EXE (Recommended)
- Download **`KlippShell Helper Suite 2.0.exe`**.
- **Advantage:** Single standalone executable with embedded ADB tools, UI assets, and all 13 language files. Creates a portable `KlippShellHelperSuite\` folder right next to the `.exe` for configs, logs, backups, downloads, and screenshots.

### Option B: Unpacked ZIP Archive (No `.exe` Required)
If you prefer not to run a packaged `.exe` or want to inspect the source code directly, download the **ZIP archive**, extract it to any folder, and run **`KlippShellHelper.bat`** (or `KlippShellHelper.hta`). It contains:
- `KlippShellHelper.hta` (Graphical User Interface)
- `KlippShellHelper.bat` (Pure Batch ADB backend – 100% without PowerShell)
- `adb.exe`, `AdbWinApi.dll`, `AdbWinUsbApi.dll` (Official Android SDK Platform-Tools)
- `assets\` & `i18n\` (Printer graphics, icons, and 13 JSON localization files)
- **Note:** Keep all files and folders together in the same directory so the launcher can locate `adb.exe`, `assets\`, and `i18n\`.

---

## 🛠️ Device Prerequisites (TV / Smartphone)

For the Helper Suite to connect to your device, **ADB Debugging** must be enabled:

### Android TV / Google TV / Fire TV
1. Open **Settings** on your TV.
2. Navigate to **System** (or *My Fire TV*) → **About**.
3. Click **Android TV OS build** (or *Build*) **7 times** consecutively until *"You are now a developer"* appears.
4. Go back to **Settings → Developer Options** and enable **USB Debugging** (and **Network / Wi-Fi Debugging**, if available).
5. Note your TV's **IP address** (found under *Settings → Network*).

### Smartphone / Tablet (Android 11+ Wireless Debugging)
1. Enable **Developer Options** (*Settings → About phone → tap Build number 7 times*).
2. Open **Developer Options** and enable **Wireless debugging**.
3. Tap **Wireless debugging** → **Pair device with pairing code** to view your pairing port and 6-digit PIN, which you can enter directly in the Helper's pairing panel.

---

## 💻 How to Use

1. Launch **`KlippShell Helper Suite 2.0.exe`** (or **`KlippShellHelper.bat`** from the unpacked ZIP folder).
2. Choose your preferred language in the top-right dropdown (13 languages supported).
3. Follow the **Setup Wizard** to scan for your 3D printer and TV/smartphone, or open **KlippShell Permissions** directly from the top bar for 1-click permission setup.
4. **Important:** Watch your TV or smartphone screen when connecting for the first time! Confirm the security prompt **"Allow USB/Wireless debugging"** (check *"Always allow from this computer"*).
5. Use the device tiles on the main overview to manage permissions, send/pull backup presets, or install updates.

---

## 🌐 Supported Languages (13 Localizations)

The interface includes full native localizations for:
- 🇩🇪 German (`Deutsch`)
- 🇬🇧 English (`English`)
- 🇪🇸 Spanish (`Español`)
- 🇫🇷 French (`Français`)
- 🇵🇱 Polish (`Polski`)
- 🇨🇿 Czech (`Čeština`)
- 🇷🇺 Russian (`Русский`)
- 🇳🇱 Dutch (`Nederlands`)
- 🇮🇹 Italian (`Italiano`)
- 🇵🇹 Portuguese (`Português`)
- 🇹🇷 Turkish (`Türkçe`)
- 🇫🇮 Finnish (`Suomi`)
- 🇩🇰 Danish (`Dansk`)

---

## 🔒 Security & Privacy

- **100% Local & Zero Tracking:** Runs completely offline on your Windows PC (aside from optional user-triggered GitHub release checks). No telemetry, no analytics, and no external servers.
- **Non-Destructive & Reversible:** Exclusively uses official Android ADB commands (`appops`, `pm`, `dumpsys`). All permissions can be revoked at any time with 1 click, and Wi-Fi port `5555` can be closed back to standard USB mode in the **Advanced** tab.

---

## 📄 License & Open-Source Credits

### License
**KlippShell Helper Suite 2.0 (for KlippShell4Creality)**  
© 2026 Ship of Agony LABs  

This application is licensed under the **Apache License, Version 2.0** (the "License"). You may not use these files except in compliance with the License. You may obtain a copy of the License at:  
http://www.apache.org/licenses/LICENSE-2.0  

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

### Third-Party Components
- **Android SDK Platform-Tools** (`adb.exe`, `AdbWinApi.dll`, `AdbWinUsbApi.dll`): Google LLC (Apache License 2.0)
- **7-Zip SFX** (`7zSD.sfx`): Igor Pavlov (GNU LGPL)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
