# Phira Pro Mobile App Package

Phira Pro（非官方改版，基于 [Phira](https://github.com/TeamFlos/phira) v0.8.2）的 Android 安装包归档。

> 本项目为**自编译**产物，与本仓库 MIT LICENSE 无关的部分见下方「授权」。

## 当前版本

| 项 | 值 |
|---|---|
| 文件 | `PhiraPro-v0.8.2-pro.16-android-arm64-v8a.apk` |
| 应用内版本 | `0.8.2-pro.16`（versionCode 82） |
| 包名 | `org.flos.phirapro` |
| ABI | 仅 `arm64-v8a`（64 位；32 位旧机不支持） |
| 最低系统 | Android 5.1（API 22），targetSdk 33 |
| 大小 | 53.3 MB |
| 签名 | 自签证书 `CN=Phira Pro`（v1 + v2） |
| SHA256 | `6ce00c866763bafc27abd86a8ad794f305dd60e6bafde9148ea273e2332135a0` |

## 安装（小米 / Redmi / POCO，MIUI & HyperOS）

1. 下载 APK 到手机（数据线、微信/QQ 文件传输均可）。
2. 允许「安装未知来源应用」：设置 → 应用设置 → 授权管理 → 安装未知应用 → 选择你用来打开文件的 App（文件管理 / 浏览器），打开开关。
3. HyperOS / MIUI 14+ 若提示「风险应用」「禁止安装」：
   - 关闭 **纯净模式**：设置 → 安全 → 纯净模式（或 应用设置 → 纯净模式），选「关闭」；
   - 或在安装拦截弹窗里点「仍然安装」。
4. **签名冲突**：本包是自签名，若手机里已装官方 Phira Pro 或别的 Pro 构建，必须先卸载旧版再装（本地成绩会丢，介意的话先进游戏设置导出成绩）。
5. 首次启动若闪退：设置 → 应用设置 → 应用管理 → Phira Pro → 存储 → 清除数据后重试；仍有问题请在 Issues 附上崩溃日志。

## 重新构建

源码构建流程见 [Phira-Pro 仓库](https://github.com/Phira-Pro/Phira-Pro) 的 `docs/development/build.md`，
需要 Rust nightly-2026-01-01、Android SDK 35、NDK 27.2.12479018、JDK 17 与 cargo-ndk，签名密钥自行生成。

## 授权

- APK 内的程序由 [Phira-Pro](https://github.com/Phira-Pro/Phira-Pro) 源码编译，遵循 **GPL-3.0**；
  本仓库的 `LICENSE`（MIT）仅适用于本仓库自行添加的文本文件，不改变 APK 本身的授权。
- Phira Pro 为非官方改版，与 TeamFlos / Phira 官方无关，问题请勿反馈给官方。
