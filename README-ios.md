# Phira Pro 0.1.0 —— iOS 构建分支

这个分支只放**改动过的文件**（overlay），不含完整源码：CI 会先拉取上游
[Phira-Pro/Phira-Pro](https://github.com/Phira-Pro/Phira-Pro) 的 `v0.8.2-pro.16`，
再把 overlay 覆盖上去构建，产物是**未签名 IPA**。

## 怎么出 IPA

1. 打开仓库的 **Actions** 页 → 左侧选 **Build iOS IPA** → 右侧 **Run workflow**
   （往本分支 push 也会自动触发）。
2. 等 macOS runner 跑完（冷编译约 20–40 分钟）。
3. 在该次运行的底部 **Artifacts** 下载 `PhiraPro-ios-unsigned-ipa`。

## 怎么装到 iPhone

苹果不允许安装未签名应用，需要自己用 Apple ID 重签：

- **Windows / macOS**：用 [Sideloadly](https://sideloadly.io/)（免费 Apple ID 即可，证书 7 天过期，需定期重签）
- **仅 macOS**：Xcode → Devices and Simulators 拖入 IPA（同样 7 天）
- 有付费开发者账号：证书 1 年有效

> 免费账号限制：最多 3 个自签名 App，7 天需重签一次。

## overlay 里有什么

与上游 `v0.8.2-pro.16` 相比的改动：

| 文件 | 改动 |
|---|---|
| `version.json` / `Cargo.toml` / `Cargo.lock` | 版本号改成 0.1.0（versionCode / CFBundleVersion 100） |
| `scripts/version.py` / `build_support/version.rs` / `xcode/Version.xcconfig` | 显示版本去掉 `-pro.N` 后缀，iOS 显示 0.1.0 |
| `prpr/src/core.rs` | 音符渲染宽度基数 0.13175016 → 0.12（判定线 12%，对齐 Phigros） |
| `prpr/src/judge.rs` | 判定改用单独的 `NOTE_HIT_RATIO_BASE`，手感与原版完全一致 |
| `prpr/src/config.rs` | 默认界面主题：强调色 `#35DFF0`、表面色 `#0F1C21` |
| `phira/src/page/home.rs` | 移除上游「检查更新」请求（本构建版本号独立，避免误报升级） |
| `assets/background.jpg` | 主界面背景（左上角原水印已修复去除） |
| `assets/respack/*` | Rrhar'il 异象风音符皮肤 + 官方打击音效 |
| `phira-android/app/build.gradle` | Android 的 versionName 同步为 0.1.0（对 iOS 无影响） |

## 已知限制

- 产物**未签名**，必须自行重签才能安装。
- 只构建 `arm64`（真机）；模拟器版本没有打包。
- iOS 端 FFmpeg 静态库由 `prpr-avc/build.rs` 在构建时从
  `TeamFlos/prpr-avc-ffmpeg` 下载（`20260730_v0` 的 `aarch64-apple-ios` 包）。
