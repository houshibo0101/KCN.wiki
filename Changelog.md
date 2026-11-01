# 更新日志

## 0.1.8

- 实验性游戏进程启动：调用打包 java 与启动计划
- 游戏 stdout/stderr 写入 KCN 日志

## 0.1.7

- 下载任务支持取消
- 增加 .part 断点续传（Range 请求）

## 0.1.6

- 新增 x86_64 JRE 与 java 启动器资源
- 按 ABI 自动选择 Java 运行时

## 0.1.5

- 新增 JVM 冒烟测试：打包 JRE java 启动器并尝试执行 java -version
- Java 页新增实验性测试按钮

## 0.1.4

- 新增启动计划生成：classpath、mainClass、Java 路径与 JVM 参数
- 实例「启动」按钮会生成启动计划并写入日志

## 0.1.3

- 新增已安装实例列表
- 支持切换当前实例
- 优化实例信息和启动占位提示

## 0.1.2

- 新增完整 assets 资源对象下载
- 新增 Fabric Loader 安装
- 版本页新增原版 / Fabric 切换
- 修复任务状态和界面细节

## 0.1.1

- 完整 assets 对象下载
- 内置 OpenJDK 21 解压
- Modrinth Mod / 光影搜索与下载
- 原生任务日志

## 0.1.0

- 独立 Android 工程 `com.kcn.launcher`
- Mojang / BMCLAPI 版本清单
- 版本元数据、client.jar、libraries 下载
- KCN 自有 Android 界面与 JS 桥
- 实时日志

## Web 设计预览

- 移动端 KCN 启动器视觉原型
- 版本 / Mod / 光影 / Java / 日志 / 设置页面
- 仅用于设计验证，不是 Android 启动器
