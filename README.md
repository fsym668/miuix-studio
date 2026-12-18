# Miuix Studio

Miuix Studio 公开仓库，目前用于发布安装包。应用源码与构建流水线位于私有仓库 `fsym668/app-build`，默认仅存放可公开下载的 APK 产物；如决定开源，会再把源码同步到本仓库。

## 最新版本

- 版本：`1.0.0`
- 包名：`com.fsym668.miuixstudio`
- 系统要求：Android 7.0+（minSdk 24），targetSdk 37（Android 17，已适配 Redmi K70）
- 签名：Android debug 签名，可直接侧载安装

### 下载

**APK 直链：**
<https://github.com/fsym668/miuix-studio/releases/download/miuix-studio-v1.0.0/MiuixStudio-v1.0.0.apk>

**发布页：**
<https://github.com/fsym668/miuix-studio/releases/tag/miuix-studio-v1.0.0>

## 应用简介

基于真实 Miuix (`0.9.5-rc06`) 与 Jetpack Compose 构建的 HyperOS 风格设计样本：

- **首页**：渐变 squircle Hero、状态卡片、快捷开关、灵感配色
- **控制中心**：快捷开关、亮度/音量滑块、媒体播放器、声音与专注
- **个性主题**：Monet 动态取色、深浅色切换、种子色与自定义调色板、10 种调色风格
- **设置**：Miuix Preference 风格分组设置与信息弹窗
