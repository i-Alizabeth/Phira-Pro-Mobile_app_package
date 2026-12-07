# Phira Pro Mobile App Package

Phira Pro（非官方改版，基于 [Phira](https://github.com/TeamFlos/phira) v0.8.2）的 Android 安装包归档。
本仓库的 APK 为**自行编译**产物，并做了外观与版本号的定制。

> APK 内的程序遵循 **GPL-3.0**（与上游一致）；本仓库 `LICENSE`（MIT）只适用于仓库内自撰的文本文件。

## 当前版本

| 项 | 值 |
|---|---|
| 文件 | `PhiraPro-v0.1.0-android-arm64-v8a.apk` |
| 版本名 / 版本号 | **0.1.0** / versionCode **100** |
| 包名 | `org.flos.phirapro` |
| ABI | 仅 `arm64-v8a`（64 位；32 位旧机不支持） |
| 最低系统 | Android 5.1（API 22），targetSdk 33 |
| 大小 | 53.14 MB |
| 签名 | 自签证书 `CN=Phira Pro`（v1 + v2） |
| SHA256 | `e1fa25a03754c3f3cfb3ababaf0d68a8dc716150b91138e1bdb6b4a258a1ba50` |

上一版 `PhiraPro-v0.8.2-pro.16-android-arm64-v8a.apk` 仍保留在仓库中，可回退安装。

## 本版定制内容

**外观**

- 主界面背景替换为 EurOtOxin 主题曲绘（左上角原图水印已修复去除）
- 音符皮肤：Rrhar'il 异象风——青色 Tap、米白 Drag、红色 Flick、白线 Hold
- 打击特效：Perfect 橙 `#FFA33C`、Good 蓝 `#B4E1FF`，8×8 共 64 帧 / 每帧 256px
- 打击音效：Phigros 官方 Tap / Drag / Flick 音
- 界面主题承认色 `#35DFF0`、表面色 `#0F1C21`（贴近曲绘的青黑 + 监护仪青）

**手感**

- 音符渲染宽度调整为判定线的 **12%**（与 Phigros 一致；原先为 13.175%）
- 判定算法未改动：击打范围、Flick 距离、保护规则与原版完全一致
- 判定预设仍可在「设置 → 谱面 → 判定设置」选择「Phigros 本家判定」

**其他**

- 已移除「检查更新」请求：本构建版本号与上游无关，不再弹出无意义的升级提示
- 成绩上传仍指向 `api.phira.pro`；如需完全离线，在设置里开启离线模式

## 安装（小米 / Redmi / POCO）

1. 下载 APK 到手机（数据线、QQ/微信文件传输均可）。
2. 设置 → 应用设置 → 授权管理 → **安装未知应用** → 允许你用来打开文件的 App。
3. 若提示「风险应用 / 禁止安装」：关闭 **纯净模式**（设置 → 安全 → 纯净模式），或在拦截弹窗点「仍然安装」。
4. **签名冲突**：本包为自签名，若已安装官方 Phira Pro 或其它构建，需先卸载旧版（本地成绩会丢失，先进游戏导出）。

## 资源包（皮肤）

游戏内「设置 → 资源包」可导入社区 `.zip` 皮肤包，与官方版行为一致。
皮肤包需包含 `info.yml`、`click/hold/flick/drag.png` 及其 `*_mh.png` 变体、`hit_fx.png`；音效 `click/drag/flick/ending.ogg` 可选。

## 重新构建

需要 Rust nightly-2026-01-01、JDK 17、Android SDK 35、NDK 27.2.12479018 与 cargo-ndk：

```bash
cd phira-android && ./gradlew assembleRelease
```

产物为 `app/build/outputs/apk/release/app-release.apk`（未配置 keystore 时为未签名包）。
