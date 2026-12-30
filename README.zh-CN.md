<div align="center">

<img src="./assets/icon.png" width="88" height="88" alt="LidKeep 图标" />

# LidKeep

**合上盖子熄灭屏幕，远端工作不断联。**

常驻 macOS 顶部状态栏的原生轻量小工具（仅 **0.22 MB**）。合盖后自动挂载 HiDPI 虚拟显示器并设为会话主屏，同时硬件级断开内置物理屏（0 亮度不烧屏），让向日葵与远端开发保持在线；断电低于阈值自动安全休眠保护电池。

[English](./README.md) · [简体中文](./README.zh-CN.md) · [中文官网](https://www.miraclemoment.online/#/pages/lidkeep/index) · [英文官网](https://www.miraclemoment.online/lidkeep/) · [下载 v1.1.0](https://github.com/chatgpt18515056062-lgtm/LidKeep-macOS/releases/latest)

</div>

---

![LidKeep 界面演示](./assets/slide-01-hero.png)

## 核心特性

- **合盖断开内置屏，秒挂虚拟显示器**：自动挂载 `2560×1440 HiDPI` 虚拟屏并设为会话主屏，通过会话级显示事务（`kCGConfigureForSession`）硬件级断开内置物理屏（0 亮度不烧屏），开盖/退出/崩溃重启自动恢复。
- **断电 10% 自动休眠 + 3% 防抖**：支持 `10% / 15% / 20% / 30%` 四档阈值；充至 +3% 或重插 AC 后自动解除保护。
- **零命令行，触控 ID 指纹一次授权**：安装、升级、卸载后台守护全图形化完成，日常开关免密秒切。
- **一键回归 macOS 默认休眠**：装包前拨关顶部开关，立刻释放虚拟屏与防息屏断言，杜绝背包闷热耗电。

## 下载与校验

- **版本**：`v1.1.0`（macOS 13.0+ · Apple Silicon · Apple 已公证免费版）
- **GitHub Releases**：[下载 LidKeep-1.1.0-arm64.dmg](https://github.com/chatgpt18515056062-lgtm/LidKeep-macOS/releases/latest)
- **高速直链（国内）**：[dl.miraclemoment.online](https://dl.miraclemoment.online/macos/lidkeep/LidKeep-1.1.0-arm64.dmg)
- **SHA-256**：`82b685ab2117817eb91f5767765a378b23dbb461a1fe79eb1b54708cdc0d6804`

## 版权声明

LidKeep 为**免费闭源软件**（保留所有权利，详见 [LICENSE](./LICENSE)）。本公开仓库仅用于正式版发行、更新日志与问题反馈。觉得好用欢迎点一颗 ⭐ **Star**！
