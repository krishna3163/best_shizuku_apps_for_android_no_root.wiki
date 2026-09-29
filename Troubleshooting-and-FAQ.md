# ❓ Shizuku Troubleshooting & FAQ

> 🌐 **Language / 语言 / Язык:**  
> **[ 🇬🇧 English ](Troubleshooting-and-FAQ)** • **[ 🇨🇳 简体中文 ](Troubleshooting-and-FAQ-zh)** • **[ 🇷🇺 Русский ](Troubleshooting-and-FAQ-ru)**

Solutions to common issues encountered when running Shizuku on non-rooted Android devices.

---

## ⚡ 1. Why does Shizuku stop running after I reboot my phone?

**Cause:**  
Android ADB daemons run in volatile memory (RAM) under UID 2000. When your device powers down or restarts, the process space is completely cleared by the kernel. Because the phone is not rooted, Android does not allow user apps to execute arbitrary boot scripts (`/etc/init.d`).

**Solution:**  
1. On Android 11+, you can restart Shizuku in **5 seconds** without a computer:
   - Ensure you are connected to Wi-Fi.
   - Go to Developer options and toggle **Wireless debugging** ON.
   - Open **Shizuku** and tap **Start** (no re-pairing required if already paired once!).
2. Alternatively, use an app like **Tasker** or **LADB** with an automation recipe to auto-restart the ADB server when connected to home Wi-Fi.

---

## 🛑 2. "Waiting for service" or Wireless Debugging pairing code popup disappears

**Cause:**  
Android switches the active Wi-Fi port each time Wireless Debugging is toggled or when changing Wi-Fi networks.

**Fix:**
1. Split-screen your display: Open **Settings** on top and **Shizuku** on the bottom.
2. Tap **"Pair device with pairing code"**.
3. Notice both the 6-digit code AND the 5-digit port (e.g. `38291`).
4. Enter the code in Shizuku's notification.
5. If the notification does not appear, tap **"Pairing"** in Shizuku again while on the same Wi-Fi.

---

## 🔋 3. Shizuku randomly dies in the background

**Cause:**  
Aggressive OEM battery management (Samsung One UI, Xiaomi HyperOS, OnePlus OxygenOS, Huawei EMUI) kills background processes.

**Fix:**
- Go to App info for **Shizuku** &rarr; **Battery** &rarr; select **"Unrestricted"**.
- Lock Shizuku in the Recent Apps carousel.
- Disable aggressive battery savers.

---

## 🔐 4. "Permission denied" when an app tries to connect to Shizuku

**Fix:**
1. Open the **Shizuku** app.
2. Tap **"Authorized applications"**.
3. Verify that the toggle next to the app (e.g., Canta, App Ops) is switched **ON**.
4. If the app is not listed, completely close the client app and re-open it to trigger the Shizuku permission prompt.
