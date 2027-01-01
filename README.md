# PeakPlayer

一款面向 Windows 的本地视频播放器，基于 **Tauri + libmpv** 构建。无广告、无账号、无统计埋点，播放数据只存在本机。

> **本仓库是 PeakPlayer 的公开站点与声明仓库，不存放应用源码。** 它只托管面向用户的隐私政策与支持页（GitHub Pages）、第三方开源组件声明与许可证全文。应用本体通过 Microsoft Store 发布。

## 站点地址

| 页面 | 地址 |
|---|---|
| 产品介绍 | https://whiteandpink.github.io/peakplayer/ |
| 隐私政策（Microsoft Store 合规 URL） | https://whiteandpink.github.io/peakplayer/privacy.html |
| 支持与常见问题 | https://whiteandpink.github.io/peakplayer/support.html |

## 第三方开源组件与对应源码

应用内置以下组件，均为**可替换的独立文件**（见发布包的 `lib/` 目录）：

| 组件 | 版本 | 许可证 | 上游 |
|---|---|---|---|
| libmpv (mpv) | v0.42.0（LGPL 构建） | LGPL-2.1-or-later | [mpv-player/mpv](https://github.com/mpv-player/mpv) · [zhongfly/mpv-winbuild](https://github.com/zhongfly/mpv-winbuild) |
| FFmpeg（由 libmpv 内置） | — | LGPL-2.1-or-later | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) |
| libmpv-wrapper | v0.1.1 | LGPL-2.1 | [nini22P/libmpv-wrapper](https://github.com/nini22P/libmpv-wrapper) |
| tauri-plugin-libmpv | 0.3.2 | MPL-2.0 | [nini22P/tauri-plugin-libmpv](https://github.com/nini22P/tauri-plugin-libmpv) |
| Tauri | — | MIT / Apache-2.0 | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) |

许可证全文见 `licenses/`，组件声明见 `THIRD-PARTY-NOTICES.txt`。

与所发 DLL 完全对应的源码包（mpv / FFmpeg / libmpv-wrapper / tauri-plugin-libmpv 源码与构建配方）发布在 [Releases](https://github.com/whiteandpink/peakplayer/releases) 页，文件名 `peakplayer-1.0.0-corresponding-source.zip`。

## 关于二进制文件

**本仓库不提交 `libmpv-2.dll` 等二进制，也不提供应用源码与构建脚本**，因此无法从本仓库构建 PeakPlayer。正式安装包通过 Microsoft Store 发布。

## 反馈

- 支持邮箱：[878124596@qq.com](mailto:878124596@qq.com)
- 缺陷与建议：[GitHub Issues](https://github.com/whiteandpink/peakplayer/issues)（Issues 为公开页面，请勿贴含私人路径、文件名的日志或截图）
- 使用问题：[支持页](https://whiteandpink.github.io/peakplayer/support.html)

## 隐私

开发者不收集、不上传任何个人信息，不包含广告、统计与崩溃上报 SDK；数据只保存在本机，仅连接用户主动添加的服务器。详见[隐私政策](https://whiteandpink.github.io/peakplayer/privacy.html)。

## 说明

PeakPlayer 是一个独立的第三方播放器项目，与任何商业播放器产品无从属或背书关系，也未使用其商标、图标或界面素材。
