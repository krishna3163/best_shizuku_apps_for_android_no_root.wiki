# 💻 Руководство для разработчиков: Интеграция API Shizuku

> 🌐 **Language / 语言 / Язык:**  
> **[ 🇬🇧 English ](Developer-Guide)** • **[ 🇨🇳 简体中文 ](Developer-Guide-zh)** • **[ 🇷🇺 Русский ](Developer-Guide-ru)**

Как использовать Shizuku в своем Android-приложении для выполнения привилегированных системных операций без Root-прав.

---

## 📦 1. Подключение зависимостей Gradle

В файл `build.gradle.kts` вашего модуля добавьте:

```kotlin
dependencies {
    val shizukuVersion = "13.1.5"

    // Основная библиотека Shizuku API
    implementation("dev.rikka.shizuku:api:$shizukuVersion")

    // Опционально: поддержка обертки Binder
    implementation("dev.rikka.shizuku:provider:$shizukuVersion")
}
```

---

## 🔑 2. Проверка состояния и запрос разрешений

```kotlin
import rikka.shizuku.Shizuku
import android.content.pm.PackageManager

object ShizukuHelper {

    fun isAvailable(): Boolean {
        return Shizuku.pingBinder()
    }

    fun hasPermission(): Boolean {
        if (!isAvailable()) return false
        return if (Shizuku.isPreV11()) {
            false
        } else {
            Shizuku.checkSelfPermission() == PackageManager.PERMISSION_GRANTED
        }
    }

    fun requestPermission(requestCode: Int) {
        if (!isAvailable()) return
        Shizuku.requestPermission(requestCode)
    }
}
```

---

## ⚡ 3. Использование `ShizukuBinderWrapper`

Shizuku позволяет подменить стандартный прокси любого системного интерфейса Binder:

```kotlin
import android.content.Context
import android.os.IBinder
import rikka.shizuku.ShizukuBinderWrapper
import rikka.shizuku.SystemServiceHelper

// Получаем системный Binder (например, PackageManager)
val rawBinder: IBinder? = SystemServiceHelper.getSystemService(Context.PACKAGE_SERVICE)
val privilegedBinder = ShizukuBinderWrapper(rawBinder)

// Передаем privilegedBinder в интерфейс AIDL:
// val pm = IPackageManager.Stub.asInterface(privilegedBinder)
```

---

## 🐚 4. Запуск shell-команд через Rish

```kotlin
import rikka.shizuku.Shizuku

fun runShell(command: String): String {
    val process = Shizuku.newProcess(arrayOf("sh", "-c", command), null, null)
    val output = process.inputStream.bufferedReader().use { it.readText() }
    process.waitFor()
    return output
}
```
