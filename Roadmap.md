# 路线图

## v0.1 下载核心（进行中）

- [x] 独立 Android 工程 `com.kcn.launcher`
- [x] KCN 自有界面和 WebView 原生桥
- [x] Mojang / BMCLAPI 版本清单
- [x] client.jar / libraries / assets 下载
- [x] Fabric Loader 安装
- [x] Modrinth Mod / 光影下载
- [x] OpenJDK 21 解压
- [x] 实时任务与日志
- [x] 实例列表与当前实例切换
- [ ] 完整真机回归

## v0.2 启动层

- [x] 启动计划（classpath / mainClass / JVM 参数）
- [x] JVM 冒烟测试（执行 java -version）
- [x] arm64 / x86_64 双 ABI 运行时
- [x] 实验性 java 进程启动
- [ ] JNI 创建 JavaVM
- [ ] 组装 classpath / JVM 参数
- [ ] LWJGL / OpenGL 渲染上下文
- [ ] 离线账户
- [ ] 启动游戏并捕获 stdout/stderr
- [ ] 崩溃上报到日志页

## v0.3 实例与账户

- [ ] 游戏实例管理（名称、版本、加载器、内存）
- [ ] Microsoft 登录
- [ ] 资源依赖自动补齐
- [ ] 光影启用与渲染器切换

## v0.4 体验

- [x] 下载断点续传
- [x] 下载任务取消
- [ ] 下载加速与镜像选择
- [ ] 触控布局
- [ ] 主题与背景
- [ ] 一键导出诊断包

## 非目标

KCN 不尝试重写 JVM 或 OpenGL 驱动。底层运行时只使用 OpenJDK、LWJGL 以及兼容的开源 Android 图形实现。
