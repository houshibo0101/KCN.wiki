# 安装指南

## 系统要求

- Android 8.0（API 26）或更高
- arm64 设备（Java 运行时解压仅支持 arm64-v8a）
- 至少 2 GB 可用空间（版本资源可能占用更多）
- 网络连接

## 下载

前往 [Releases](https://github.com/houshibo0101/KCN/releases) 下载最新 `KCN-core-*.apk` 和对应 `.sha256` 文件。

当前 `0.1.3`：

- 大小：约 27 MB
- SHA-256：`6896DEA374778081178EC224CD0F8EA939DAA58DC3175D5F2787A0291478AA37`

## 安装步骤

1. 将 APK 传到手机
2. 在文件管理器中允许「安装未知应用」
3. 安装并打开「KCN启动器」
4. 首次启动无需存储权限；文件写入应用私有外部目录

## 数据目录

```text
/sdcard/Android/data/com.kcn.launcher/files/minecraft/
  versions/
  libraries/
  assets/
  mods/
  shaderpacks/
```

## 首次使用

1. 在首页选择游戏版本；可切换「原版 / Fabric」
2. 点击版本行开始下载
3. 等待 client.jar、libraries 和 assets 下载完成
4. 在「资源」页搜索并下载 Mod / 光影
5. 在「Java」页安装内置 OpenJDK 21
6. 在「日志」页查看下载、网络和错误日志

## 已知限制

- **当前版本不能真正启动游戏**；JVM / LWJGL 启动层未接入
- Forge / NeoForge 安装器未实现
- 未实现 Microsoft 登录
- 国内网络下 Mojang 资源可能较慢，版本清单会自动尝试 BMCLAPI

## 排查

如果下载失败：

1. 打开「日志」页查看 ERROR 行
2. 确认网络可访问 `piston-meta.mojang.com` 或 `bmclapi2.bangbang93.com`
3. 在 GitHub Issues 附上日志和手机型号
