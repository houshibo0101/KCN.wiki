# 项目架构

## 总览

```text
Android Activity
  └─ WebView (KCN UI, HTML/CSS/JS)
       └─ KCNNative JavaScript bridge
            └─ KcnBridge.java
                 ├─ VersionRepository  (Mojang / BMCLAPI)
                 ├─ Downloader         (client / libraries / assets)
                 ├─ Fabric loader      (Fabric Meta)
                 ├─ ResourceClient     (Modrinth)
                 ├─ JavaRuntime        (OpenJDK extraction)
                 └─ LogBus             (JS events + native log)

未来：
  JVM / LWJGL runtime -> Minecraft process
```

## Android 层

### MainActivity

- 全屏 WebView
- 加载 `file:///android_asset/web/index.html`
- 注册 `KCNNative` JS 接口
- 将 WebView console 日志转发到 KCN 日志

### KcnBridge

负责所有真实网络与文件操作：

- `loadVersions()` / `repairManifest()`
- `installVersion()` / `installVersionWithLoader()`
- `searchResources()` / `installResource()`
- `installJava()` / `getJavaStatus()`
- `getLogs()` / `clearLogs()`
- 通过 `evaluateJavascript` 回调 `window.KCN.on*`

网络清单优先 `piston-meta.mojang.com`，失败后尝试 `bmclapi2.bangbang93.com`。

## 文件布局

```text
files/minecraft/
  versions/<id>/<id>.json
  versions/<id>/<id>.jar
  versions/<id>/.installed.json
  libraries/<maven path>
  assets/indexes/<id>.json
  assets/objects/<xx>/<hash>
  mods/
  shaderpacks/
```

## Fabric Loader

1. 请求 `fabric-meta/v2/versions/loader/<game>`
2. 选择第一个 Loader 版本
3. 请求 `profile/json`
4. 写入 `versions/fabric-loader-<loader>-<game>/<id>.json`
5. 按 Maven 坐标下载依赖库

## Java 运行时

`installJava("21")` 将内置的 `universal.tar.xz` 和 `bin-arm64.tar.xz` 解压到：

```text
files/runtime/jre21/
```

目前只完成解压，尚未通过 JNI 创建 JVM。

## 启动层计划

启动层独立于 UI，计划使用 OpenJDK + LWJGL / Android OpenGL 兼容运行时，实现：

- JNI 创建 JavaVM
- 组装 Minecraft classpath 和 arguments
- 创建 Android GL Surface / 输入桥
- 传递离线账户与启动参数
- 捕获 stdout/stderr 到日志

## 为什么不用 WebView 直接启动

Minecraft Java 版需要真实 JVM 和 OpenGL/LWJGL 渲染栈，浏览器无法提供 Java 进程和原生图形上下文。KCN 的 WebView 只负责 UI，启动必须走原生层。
