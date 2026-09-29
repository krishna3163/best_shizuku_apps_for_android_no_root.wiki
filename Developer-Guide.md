# 💻 Shizuku Developer Integration Guide

> 🌐 **Language / 语言 / Язык:**  
> **[ 🇬🇧 English ](Developer-Guide)** • **[ 🇨🇳 简体中文 ](Developer-Guide-zh)** • **[ 🇷🇺 Русский ](Developer-Guide-ru)**

How to integrate Shizuku into your Android app to execute privileged system operations without requiring root access.

---

## 📦 1. Adding Dependencies

Add the official Shizuku API artifacts to your app's `build.gradle.kts` (or `build.gradle`):

```kotlin
dependencies {
    val shizukuVersion = "13.1.5"

    // Core Shizuku API
    implementation("dev.rikka.shizuku:api:$shizukuVersion")

    // Optional: Shizuku provider wrapper for IPC binder handling
    implementation("dev.rikka.shizuku:provider:$shizukuVersion")
}
```

---

## 🔑 2. Checking Service Status & Requesting Permission

Before making any system API calls, verify if the Shizuku server is running and request user authorization:

```kotlin
import rikka.shizuku.Shizuku
import android.content.pm.PackageManager

object ShizukuHelper {

    fun isShizukuAvailable(): Boolean {
        return Shizuku.pingBinder()
    }

    fun hasPermission(): Boolean {
        if (!isShizukuAvailable()) return false
        return if (Shizuku.isPreV11()) {
            false
        } else {
            Shizuku.checkSelfPermission() == PackageManager.PERMISSION_GRANTED
        }
    }

    fun requestPermission(requestCode: Int) {
        if (Shizuku.isPreV11()) return
        Shizuku.requestPermission(requestCode)
    }
}
```

---

## ⚡ 3. Executing Commands via `ShizukuBinderWrapper`

Shizuku provides a `ShizukuBinderWrapper` that replaces Android's standard `IBinder` proxy with one routed through the Shizuku ADB daemon:

```kotlin
import android.content.Context
import android.os.IBinder
import rikka.shizuku.ShizukuBinderWrapper
import rikka.shizuku.SystemServiceHelper

// Example: Interacting with IPackageManager
val packageManagerBinder: IBinder? = SystemServiceHelper.getSystemService(Context.PACKAGE_SERVICE)
val shizukuBinder = ShizukuBinderWrapper(packageManagerBinder)

// Now pass shizukuBinder to your AIDL interface proxy:
// val pm = IPackageManager.Stub.asInterface(shizukuBinder)
```

---

## 🐚 4. Executing Shell Commands with Rish

If your app needs to run ADB commands (e.g., `pm uninstall --user 0 com.bloatware.app`):

```kotlin
import rikka.shizuku.Shizuku

fun runAdbCommand(command: String): String {
    val process = Shizuku.newProcess(arrayOf("sh", "-c", command), null, null)
    val output = process.inputStream.bufferedReader().use { it.readText() }
    process.waitFor()
    return output
}
```

---

## 🛡️ Best Practices
1. **Graceful Fallback**: Always check `Shizuku.pingBinder()` before accessing privileged code paths.
2. **Listen to Events**: Register `Shizuku.addRequestPermissionResultListener` and `Shizuku.addBinderReceivedListener`.
3. **No Modification**: Never embed private keys or modify external binaries.
