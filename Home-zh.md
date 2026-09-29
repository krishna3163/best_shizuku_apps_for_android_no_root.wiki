# 🚀 Best Shizuku Apps 安卓免 Root 极客知识库与百科

> 🌐 **Language / 语言 / Язык:**  
> **[ 🇬🇧 English ](Home)** • **[ 🇨🇳 简体中文 ](Home-zh)** • **[ 🇷🇺 Русский ](Home-ru)**

欢迎来到 **[Best Shizuku Apps for Android (No Root)](https://github.com/krishna3163/best_shizuku_apps_for_android_no_root)** 项目的官方中文百科与完整文档指南。

本项目旨在为广大安卓爱好者、玩机发烧友和隐私极客提供全方位的免 Root 玩机方案，无需解锁 Bootloader，无需触发三星 Knox 熔断或 Google Play 完整性检查，即可安全实现系统级应用卸载与精简、后台省电冻结、细粒度权限管理、全局防火墙设置与自动化流。

---

## 🧭 知识库快速导航

| 指南分类 | 核心内容 | 适用人群 |
| :--- | :--- | :--- |
| ⚙️ **[安装与无线配对教程](Setup-Guide-zh)** | 详细讲解在 Android 11–15 上免电脑通过无线调试配对并启动 Shizuku。 | 入门与所有用户 |
| ⭐ **[精选必备应用分类](Top-Picks-and-Catalog-zh)** | 汇集最受好评的 Shizuku 核心神器（Canta、App Ops、雹 Hail、Athena 等）。 | 玩机进阶 |
| ❓ **[常见疑难解答与排错](Troubleshooting-and-FAQ-zh)** | 解决手机重启后服务停止、国产定制系统杀后台、配对码不弹出等疑难杂症。 | 故障排除 |
| 💻 **[开发者 API 接入指南](Developer-Guide-zh)** | 如何在自己的安卓 App 中引入 `moe.shizuku:api`，调用高权限 Binder 接口。 | 安卓开发者 |

---

## 📱 什么是 Shizuku？

**[Shizuku](https://shizuku.rikka.app/zh-hans/)** 是由 **Rikka（白衣少侠）** 团队开发的开源安卓框架。它通过在手机本地运行一个具备 `adb` 或 `system` 权限（UID 2000）的常驻守护进程，让普通应用能够直接以特权身份调用安卓系统底层 API。

```
+-----------------------------------------------------------+
|                    安卓用户空间应用程序                   |
|                                                           |
|  +--------------------+        +-----------------------+  |
|  |     Canta 卸载     |        |     App Ops 权限      |  |
|  +---------+----------+        +-----------+-----------+  |
|            |                               |              |
|            +---------------+---------------+              |
|                            | (Binder IPC 跨进程通信)       |
|                            v                              |
|                +-----------------------+                  |
|                |    Shizuku 服务守护   |                  |
|                |   (UID 2000 / adb)    |                  |
|                +-----------+-----------+                  |
|                            |                              |
+----------------------------|------------------------------+
                             v
                 Android 系统服务与底层框架
     (PackageManagerService, AppOpsService, NetworkManagement)
```

### 为什么选择 Shizuku 而不是传统 Root？
- 🛡️ **安全且不破保**：无需解 BL 锁，不熔断三星 Knox，银行 App、指纹支付、DRM 高清播放（Widevine L1）全部完美正常使用。
- ⚡ **原生 Binder 高性能通信**：相比于传统 `su -c` 频繁启动 Linux 子进程，Shizuku 通过 AIDL Binder 进行内存级调用，毫秒级响应，几乎零耗电。
- 🔒 **权限授予清晰可控**：Shizuku 拥有完善的授权管理面板，每个第三方应用的系统权限均可按需开启或随时收回。

---

## 📬 联系维护者与加入社区

有新应用推荐、文档改进建议或合作交流？欢迎直接联系：

- ✈️ **Telegram**: [@kk3163019](https://t.me/kk3163019)
- 📸 **Instagram**: [@krishna.0858](https://www.instagram.com/krishna.0858/?hl=en)
- 💼 **LinkedIn**: [Krishna on LinkedIn](https://www.linkedin.com/in/krishna0858/)
