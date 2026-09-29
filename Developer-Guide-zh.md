# 💻 Shizuku 开发者接入与 API 实战指南

> 🌐 **Language / 语言 / Язык:**  
> **[ 🇬🇧 English ](Developer-Guide)** • **[ 🇨🇳 简体中文 ](Developer-Guide-zh)** • **[ 🇷🇺 Русский ](Developer-Guide-ru)**

本文档面向 Android 开发者，介绍如何在自己的应用程序中集成 Shizuku API，以在免 Root 手机上直接获得系统级特权调用能力。

---

## 📦 1. 添加 Gradle 依赖

在你的 App 模块的 `build.gradle.kts`（或 `build.gradle`）中引入官方依赖：

```kotlin
dependencies {
    val shizukuVersion = "13.1.5"

    // 核心 Shizuku 客户端 API
    implementation("dev.rikka.shizuku:api:$shizukuVersion")

    // 可选：Binder 跨进程通信封装支持
    implementation("dev.rikka.shizuku:provider:$shizukuVersion")
}
```

---

## 🔑 2. 服务存活检查与动态权限申请

在调用系统特权接口前，必须先检测 Shizuku 守护进程是否处于运行状态，并向用户申请授权：

```kotlin
import rikka.shizuku.Shizuku
import android.content.pm.PackageManager

object ShizukuManager {

    /** 检查 Shizuku 服务当前是否在线 */
    fun isAvailable(): Boolean {
        return Shizuku.pingBinder()
    }

    /** 检查当前 App 是否已获得特权授权 */
    fun hasPermission(): Boolean {
        if (!isAvailable()) return false
        return if (Shizuku.isPreV11()) {
            false
        } else {
            Shizuku.checkSelfPermission() == PackageManager.PERMISSION_GRANTED
        }
    }

    /** 向用户弹出 Shizuku 授权窗口 */
    fun requestPermission(requestCode: Int) {
        if (!isAvailable()) return
        Shizuku.requestPermission(requestCode)
    }
}
```

---

## ⚡ 3. 使用 `ShizukuBinderWrapper` 进行 Binder 劫持

Shizuku 的核心优势是可以通过内存 Binder 代理，将任意系统服务的 Binder 替换为具备 ADB 特权的远程 Binder：

```kotlin
import android.content.Context
import android.os.IBinder
import rikka.shizuku.ShizukuBinderWrapper
import rikka.shizuku.SystemServiceHelper

// 获取系统服务原始 Binder（例如 PackageManager 或 AppOpsService）
val rawBinder: IBinder? = SystemServiceHelper.getSystemService(Context.PACKAGE_SERVICE)

// 使用 Shizuku 包装器对其进行特权封装
val privilegedBinder = ShizukuBinderWrapper(rawBinder)

// 传入 AIDL Stub 即可调用被系统隐藏或受保护的方法！
// val iPm = IPackageManager.Stub.asInterface(privilegedBinder)
```

---

## 🐚 4. 使用 Rish 执行特权 ADB Shell 脚本

如果你的应用需要直接执行类似终端的命令（例如静默卸载、设置全局代理、读取电池健康日志）：

```kotlin
import rikka.shizuku.Shizuku

fun executeAdbShell(command: String): String {
    val process = Shizuku.newProcess(arrayOf("sh", "-c", command), null, null)
    val result = process.inputStream.bufferedReader().use { it.readText() }
    process.waitFor()
    return result
}
```
