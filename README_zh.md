# Vidzer

> 功能强大的现代视频播放器

<p align="center">
  <img src="https://vidzer.app/apple-icon.png" alt="Vidzer" width="128">
</p>
<p align="center">
    <a href="https://github.com/vidzer-app/vidzer-releases/blob/main/README.md">README</a> |
    <a href="https://github.com/vidzer-app/vidzer-releases/blob/main/README_zh.md">中文文档</a> |
    <a href="https://vidzer.app/zh">官网</a>
</p>

## 介绍

Vidzer 支持播放本地、NAS 以及 Emby、Jellyfin、Plex 服务器上的视频，提供舒适、流畅的观影体验。支持聚合多个源，每个源保留各自的海报、进度和观看记录，一站式管理您的影片。

播放内核基于 mpv 与 FFmpeg，兼容所有常见格式，不用装解码包，也不用转格式。同时内置学习模式，在每句字幕下显示译文，用你正在追的剧学外语。

如果遇到问题或者有功能需求，欢迎提交 issue，您的支持和反馈是我们最大的提升动力。

## 下载

推荐到[官网](https://vidzer.app/zh#download)下载，或者你可以到 [GitHub Releases](https://github.com/vidzer-app/vidzer-releases/releases/latest)。

| 平台 | 下载 |
| --- | --- |
| macOS（Apple 芯片） | [下载](https://vidzer.app/api/download/arm64) |
| macOS（Intel） | [下载](https://vidzer.app/api/download/x64) |
| Windows（x64 安装版） | [下载](https://vidzer.app/api/download/windows-x64) |
| Windows（x64 免安装版） | [下载](https://vidzer.app/api/download/windows-x64-portable) |
| Android（Google Play） | [前往 Google Play](https://play.google.com/store/apps/details?id=app.vidzer.vidzer&hl=zh) |
| Android（ARM64） | [下载](https://vidzer.app/api/download/android-arm64) |
| Android（ARM 32 位） | [下载](https://vidzer.app/api/download/android-arm) |
| Android（x86_64） | [下载](https://vidzer.app/api/download/android-x64) |
| Android（通用版） | [下载](https://vidzer.app/api/download/android-universal) |

Android 版同样适用于 Android TV。不确定选哪个 APK 时，下载通用版即可。

系统要求：macOS 12 及以上，64 位 Windows 10 及以上，Android 7.0 及以上。

无需注册账号。添加文件或服务器，即刻开始观看。

## 功能特性

| 功能 | 状态 |
| --- | --- |
| 核心播放功能（mpv + FFmpeg） | ✅ 支持 |
| 统一媒体库（海报、进度、观看记录） | ✅ 支持 |
| 跳过片头片尾 | ✅ 支持 |
| 小窗模式 | ✅ 支持 |
| 在线找字幕（OpenSubtitles） | ✅ 支持 |
| 进度条预览 | ✅ 支持 |
| 记住音轨与字幕 | ✅ 支持 |
| 断点续播 | ✅ 支持 |
| 学习模式 | ✅ 支持 |

### 学习模式

学习模式在每句字幕下显示译文。鼠标停在单词上即可查词，查词时播放暂停，移开后自动继续。

| 功能 | 说明 |
| --- | --- |
| 悬停查词 | 释义和音标直接显示在画面上，点一下就能听发音 |
| 句子导航 | 退回上一句再听一遍，或者跳到下一句 |
| 字幕列表 | 整集字幕排在画面旁边，点任意一句就跳过去 |
| 字幕样式 | 原文和译文的字号、字重、颜色分别设置 |
| 译文语言 | 支持 12 种语言，包括中文、日语、韩语、西班牙语和法语 |

## 支持格式

| 类型 | 格式 |
| --- | --- |
| 视频 | MKV、MP4、MOV、AVI、WebM、TS、M2TS、WMV、H.264、HEVC、AV1、VP9、MPEG-2 |
| 音频 | AAC、AC-3、E-AC-3、DTS、TrueHD、FLAC、Opus、MP3 |
| 字幕 | SRT、ASS、SSA、PGS、VobSub、WebVTT |

## 媒体源

| 来源 | 状态 |
| --- | --- |
| Emby | ✅ 支持 |
| Jellyfin | ✅ 支持 |
| Plex | ✅ 支持 |
| WebDAV | ✅ 支持 |
| SMB | ✅ 支持 |
| NFS | ✅ 支持 |
| FTP | ✅ 支持 |
| 本地文件夹 | ✅ 支持 |

## 操作系统

| 平台 | 状态 |
| --- | --- |
| macOS（Apple 芯片 / Intel） | ✅ 支持 |
| Windows（x64，安装版 / 免安装版） | ✅ 支持 |
| Android | ✅ 支持 |
| Android TV | ✅ 支持 |

## 价格

一次购买，永久使用。

| 功能 | 免费版 | Pro |
| --- | --- | --- |
| 视频播放 | ✅ | ✅ |
| Jellyfin / Emby / Plex 服务器 | 3 个 | 不限 |
| 本地文件 / WebDAV / SMB / NFS / FTP | ✅ | ✅ |
| 跳过片头片尾 | ❌ | ✅ |
| 学习模式：悬停查词 | ✅ | ✅ |
| 学习模式：字幕样式 | ✅ | ✅ |
| 学习模式：句子导航 | ❌ | ✅ |
| 学习模式：字幕列表 | ❌ | ✅ |

Vidzer Pro 为终身授权，一次性付款，最多可在 3 台设备上使用。不是订阅制，激活后断网也可正常使用。详情见[价格页面](https://vidzer.app/zh#pricing)。

## 支持

- [问题反馈](https://github.com/vidzer-app/vidzer-releases/issues/new)
- [Telegram](https://t.me/+71lcg5GEq0w5MDhh)
- 邮箱：[support@vidzer.app](mailto:support@vidzer.app)

## 声明

Vidzer 是闭源产品，GitHub 仓库仅用于发行及接受产品反馈。

Emby、Jellyfin、Plex 为其各自所有者的商标。
