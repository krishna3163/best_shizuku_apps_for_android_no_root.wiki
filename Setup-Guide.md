# ⚙️ Shizuku Setup & Wireless ADB Pairing Guide

> 🌐 **Language / 语言 / Язык:**  
> **[ 🇬🇧 English ](Setup-Guide)** • **[ 🇨🇳 简体中文 ](Setup-Guide-zh)** • **[ 🇷🇺 Русский ](Setup-Guide-ru)**

This guide walks you through setting up Shizuku on non-rooted Android devices using **Wireless ADB** (Android 11+) or **Computer USB ADB** (Android 8.0–10).

---

## 📋 Prerequisites

1. An Android phone running **Android 8.0 or newer** (Android 11+ recommended for on-device wireless setup).
2. Wi-Fi connection (for Android 11+ Wireless Debugging).
3. The official **[Shizuku app](https://github.com/RikkaApps/Shizuku/releases)** installed.

---

## 📶 Method 1: Wireless ADB Setup (Android 11+) — No PC Needed

This is the recommended method because it can be done entirely on your phone without connecting to a computer.

### Step 1: Enable Developer Options
1. Open phone **Settings** &rarr; **About phone**.
2. Tap **Build number** 7 times rapidly until you see the toast message *"You are now a developer!"*.

### Step 2: Enable Wireless Debugging
1. Go to **Settings** &rarr; **System** (or Additional Settings) &rarr; **Developer options**.
2. Scroll down and toggle ON **Wireless debugging**.
3. When prompted, check *"Always allow on this network"* and tap **Allow**.

### Step 3: Pair Shizuku with Wireless Debugging
1. Open the **Shizuku** app.
2. Under the **Start via Wireless Debugging** section, tap **Pairing**.
3. Tap **Developer options** (this takes you directly to the developer settings screen).
4. Tap directly on the text **"Wireless debugging"** (not just the toggle switch).
5. Tap **"Pair device with pairing code"**.
6. A popup will appear displaying a 6-digit Wi-Fi pairing code and port.
7. Shizuku will show a persistent notification: *"Pairing service found - Enter pairing code"*.
8. Pull down your notification shade, enter the 6-digit code, and tap **Send**.
9. You will see a notification: *"Pairing successful"*.

### Step 4: Start the Shizuku Service
1. Return to the **Shizuku** app.
2. Tap the **Start** button under Wireless Debugging.
3. The terminal window will run the startup script, and the main screen will update to:  
   **`Shizuku is running (Version 13.x.x, adb)`**.

---

## 💻 Method 2: Computer USB ADB Setup (Android 8.0+)

For devices running Android 8.0 to Android 10, or if your phone does not support Wireless Debugging:

1. Enable **USB Debugging** in Developer options.
2. Connect your phone to your PC via USB cable.
3. Download Android Platform-Tools on your PC.
4. Run the following command in PowerShell / Terminal:
   ```bash
   adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh
   ```
5. Shizuku will start immediately and remain active until reboot.

---

## 🛠️ OEM-Specific Adjustments

### Xiaomi / Redmi / POCO (MIUI & HyperOS)
- In Developer options, enable **"USB debugging (Security settings)"** (requires Xiaomi SIM card sign-in).
- Disable **"MIUI Optimization"** or grant Shizuku "Autostart" and set battery to "No restrictions".

### Samsung (One UI)
- Go to **Battery** &rarr; **Background usage limits** &rarr; **Never sleeping apps** &rarr; Add **Shizuku**.
- Disable **"Auto restart"** in Device care if you want the service to persist.

### OnePlus / OPPO / Realme (ColorOS / OxygenOS)
- Turn off **"Deep optimization"** and lock Shizuku in the Recent Apps overview.
