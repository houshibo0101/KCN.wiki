Welcome to the KCN wiki!

# KCN 启动器

KCN 是一个独立开发的 Android Minecraft Java 版启动器项目，目标是做出一个真正可用的移动端启动器：自有界面、真实下载、运行时管理、实例与日志，而不是套壳。

![KCN Android](https://raw.githubusercontent.com/houshibo0101/KCN/main/docs/images/android-home.png)

## 当前阶段

**KCN Core 0.1.2 是开发里程碑，尚不能启动游戏。**

| 能力 | 状态 |
| --- | --- |
| Mojang / BMCLAPI 版本清单 | ✅ |
| client.jar / libraries / assets | ✅ |
| Fabric Loader 安装 | ✅ |
| Modrinth Mod / 光影下载 | ✅ |
| OpenJDK 21 解压 | ✅ |
| 实例列表与当前实例切换 | ✅ |
| 下载队列与实时日志 | ✅ |
| JVM / LWJGL 启动层 | 🚧 未完成 |
| Forge / NeoForge / 登录 / 触控 | ⏳ 计划中 |

## 快速开始

1. 从 [Releases](https://github.com/houshibo0101/KCN/releases) 下载 `KCN-core-0.1.8.apk`
2. 在 Android 8.0+ 的 arm64 手机上安装
3. 打开 KCN，选择版本并下载（首次会下载完整 assets）
4. 在「Java」页解压内置 OpenJDK 21
5. 当前版本可验证真实下载和资源安装，但启动层仍在开发中

> 调试签名 APK，安装时可能提示未知来源应用。

## 文档导航

- [[安装指南|Installation]]
- [[构建指南|Build]]
- [[项目架构|Architecture]]
- [[路线图|Roadmap]]
- [[更新日志|Changelog]]
- [[开源与致谢|Credits]]

## 链接

- [GitHub 仓库](https://github.com/houshibo0101/KCN)
- [Releases](https://github.com/houshibo0101/KCN/releases)
- [Issues](https://github.com/houshibo0101/KCN/issues)

## 说明

KCN 与 Mojang Studios、Microsoft、FCL-Team 无隶属关系。Minecraft 是 Mojang Studios 的商标。项目以 GPL-3.0 发布，详见 [[开源与致谢|Credits]]。
