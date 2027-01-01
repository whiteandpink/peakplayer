# PeakPlayer

一款面向 Windows 的本地视频播放器，基于 **Tauri + libmpv** 构建。无广告、无账号、无统计埋点，播放数据只存在本机。

> 本仓库同时承担两个职责：存放应用源码与构建配置，并托管面向用户的 **隐私政策与支持页**（GitHub Pages）。

## 站点地址

启用 Pages 后可通过以下地址访问（路径以 `docs/` 为准）：

| 页面 | 用途 |
|---|---|
| `index.html` | 产品介绍与特性 |
| `privacy.html` | 隐私政策（Microsoft Store 合规 URL） |
| `support.html` | 支持与常见问题 |

## 第三方开源组件

应用内置以下组件，均为 **可替换的独立文件**（见发布包的 `lib/` 目录）：

| 组件 | 版本 | 许可证 | 上游 |
|---|---|---|---|
| libmpv (mpv) | v0.42.0（LGPL 构建） | LGPL-2.1-or-later | [mpv-player/mpv](https://github.com/mpv-player/mpv) · [zhongfly/mpv-winbuild](https://github.com/zhongfly/mpv-winbuild) |
| FFmpeg（由 libmpv 内置） | — | LGPL-2.1-or-later | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) |
| libmpv-wrapper | — | LGPL-2.1 | [nini22P/libmpv-wrapper](https://github.com/nini22P/libmpv-wrapper) |
| tauri-plugin-libmpv | — | MPL-2.0 | [nini22P/tauri-plugin-libmpv](https://github.com/nini22P/tauri-plugin-libmpv) |
| Tauri | — | MIT / Apache-2.0 | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) |

许可证全文见 `licenses/`，组件声明见 `THIRD-PARTY-NOTICES.txt`。

## 关于二进制文件

**本仓库不提交 `libmpv-2.dll` 等二进制。** 原因有两个：单文件约 99 MB，超过 GitHub 的单文件限制；且二进制会让仓库体积不可逆地膨胀。

- 需要构建/运行时，请从上述上游项目获取对应的 LGPL 构建，放入 `lib/`。
- 正式安装包通过 Microsoft Store 与 Release 页发布。

具体忽略规则见 [`.gitignore`](.gitignore)。

## 构建（概述）

```bash
# 前端依赖
npm install

# 准备本地库：将 libmpv-2.dll 与 libmpv-wrapper.dll 放入 lib/

# 开发
npm run tauri dev

# 打包
npm run tauri build
```

> 实际脚本以仓库根目录的 `package.json` 与 `src-tauri/tauri.conf.json` 为准。

## 反馈

- 缺陷与建议：[GitHub Issues](https://github.com/whiteandpink/peakplayer/issues)
- 使用问题：[支持页](support.html)

提交 issue 前建议先看一次支持页的常见问题，并附上版本号、Windows 版本、显卡型号、出问题的文件格式（容器 / 视频编码 / 音频编码）。

## 隐私

不收集、不上传任何个人信息，不包含广告、统计与崩溃上报 SDK。详见[隐私政策](privacy.html)。

## 说明

PeakPlayer 是一个独立的第三方播放器项目，与任何商业播放器产品无从属或背书关系，也未使用其商标、图标或界面素材。
