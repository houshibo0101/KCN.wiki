# 构建指南

## 环境

- JDK 17
- Android SDK 34
- Gradle 8.10.2（项目自带 wrapper）

## Android

```bash
cd android-app
```

创建 `local.properties`：

```properties
sdk.dir=/absolute/path/to/android-sdk
```

构建 Debug APK：

```bash
./gradlew assembleDebug
```

产物：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 签名

当前发布包使用本地调试签名。若要发布正式版本，请创建自己的 keystore，并在 `app/build.gradle` 中配置 release signingConfig。

```bash
keytool -genkeypair -v -keystore kcn-release.jks -alias kcn -keyalg RSA -keysize 2048 -validity 10000
```

不要将 keystore、密码或 token 提交到仓库。

## Web 预览

仓库根目录是 KCN 的 Web 设计预览：

```bash
npm install
npm run dev
```

生产构建：

```bash
npm run build
```

## 代码结构

```text
android-app/app/src/main/java/com/kcn/launcher/MainActivity.java
android-app/app/src/main/java/com/kcn/launcher/KcnBridge.java
android-app/app/src/main/assets/web/
android-app/app/src/main/assets/runtime/jre21/
```

## 当前构建限制

- 内置 OpenJDK 压缩包体积约 25 MB，已随源码仓库提供
- 启动层尚未接入，所以构建产物只能做下载、资源管理和 Java 解压
- 项目未在真机上完成启动回归
