<p align="center">
      <img src="assets/logo.svg" alt="CreatorHub Logo" width="92" height="92">
</p>

<h1 align="center">CreatorHub</h1>

<p align="center">
  A <strong>local-first multi-platform monitoring, scraping &amp; social media matrix workbench</strong> supporting <strong>11 platforms</strong>: <strong>Douyin, Xiaohongshu, RedNote, Kuaishou, WeChat Channels, Bilibili, TikTok, Instagram, X (Twitter), Facebook, and YouTube</strong>.
</p>

<p align="center">
      <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg">
      <img alt="CreatorHub Local-First 11-Platform Monitoring, Scraping and Matrix Workbench Preview" src="assets/hero-banner.svg" width="100%">
    </picture>
</p>

CreatorHub unifies **multi-platform account matrix & AdsPower antidetect browser hosting**, **keyword & personalized home-feed discovery**, **creator profile / comment / danmaku monitoring with viral growth alerts**, **3-tier video/image transcript extraction & AI viral script breakdown**, **staggered cross-platform matrix publishing & unified DM inbox**, and a **built-in streaming AI assistant + local read-only MCP Server**. All login sessions, SQLite databases, and media files stay 100% on your machine.

> The online preview uses sanitized sample data to showcase the UI and workflows. Real login, scraping, downloading, and publishing run strictly locally on your computer.

## Core Capabilities

| Module | Highlights |
|---|---|
| **Scraping & Feed Discovery** | 11-platform keyword search, **personalized home-feed collection & deduplicated topic discovery**, watermark-free media/cover downloads, and CLI downloader |
| **Monitoring & Growth Alerts** | Second-level creator profile / comment / danmaku watchers, **sliding-window view & like growth alerts**, and Feishu / DingTalk / Bark / Telegram / Webhook notifications |
| **Transcripts & AI Breakdown** | 3-tier pipeline (native subtitles → ASR transcription → visual OCR), top-comment context fusion, and export to TXT / SRT / Markdown / Excel + sidecar files |
| **Matrix Publishing & Engagement** | 11-platform staggered batch cross-posting, local & platform draft boxes, custom video covers, unified DM inbox, and auto-comment rules with manual review |
| **Isolation, Anti-Risk & MCP** | Isolated profiles & proxy pool, **AdsPower Local API browser hosting**, configurable risk control, streaming **AI Assistant**, and local read-only **MCP Server** |

## Platform Capabilities

| Platform | Key Features |
|---|---|
| **Douyin** | Creator profile / comment / danmaku monitoring, keyword & feed collection, official Douyin Open CLI channel, downloads, publishing & DM |
| **Xiaohongshu (RED)** | Profile note / comment monitoring, keyword & feed collection, downloads, image/video publishing (with draft box support) & DM |
| **RedNote (Overseas)** | Strict 4-domain isolation (`rednote.com`), keyword & feed collection, profile & read-only comment monitoring, downloads, own-account management & publishing |
| **Kuaishou** | Profile / comment monitoring, keyword & feed collection, downloads & publishing |
| **WeChat Channels** | Own-account works, analytics & publishing (collections + mini-program/article/drama link attachments); connect local desktop WeChat for keyword & feed collection, profile/comment monitoring & encrypted video decryption |
| **TikTok** | Keyword & feed video collection, profile / comment monitoring, downloads, video publishing & user engagement workflows |
| **Bilibili** | Keyword & feed collection, creator videos & dynamic posts monitoring, comments & XML danmaku monitoring, lossless downloads, video/post publishing & DM |
| **Instagram** | Keyword / `#hashtag` & feed collection, profile & comment monitoring, carousel & Reels downloads, single/carousel/Reels/Story publishing & Direct DM |
| **X (Twitter)** | Keyword / operator & feed tweet collection, profile & thread reply monitoring, original images & highest-bitrate video downloads, text / up to 4 images / video tweets (reply controls & first-reply threads), retweet/quote & DM |
| **Facebook** | SSR + dynamic GraphQL protocol scraping with isolated browser fallback, keyword & feed collection, personal/Page/Group monitoring, post/Reels/Watch downloads, multi-target publishing (Feed / Profile+ Page via `i_user` / Groups / Story + first comment), reactions/group actions & Messenger DM |
| **YouTube** | SSR `ytInitialData` + Innertube Web (`/youtubei/v1/*`) + `SAPISIDHASH` scraping with isolated browser fallback, filtered keyword & feed collection, channel videos & Shorts monitoring, `yt-dlp` + FFmpeg lossless MP4 muxing, YouTube Studio uploads (multi-channel / tags / playlists / thumbnails / premiere / first comment), engagement & organic watch warmup |

> All 11 platforms integrate with **growth monitoring & alerts**, **Unified Media Hub**, **AI transcript breakdown**, and **cross-platform matrix publishing**.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [CreatorHub-x64.7z](../../releases) | Run installer → launch CreatorHub |
| **Linux x64** | [CreatorHub-Linux-x64.run](../../releases) | `chmod +x` → run installer |

The Windows setup wizard supports custom installation paths such as `D:\CreatorHub`. CreatorHub prepares the local workbench automatically — open the dashboard and sign in to your accounts.

Supports Windows 10/11 x64 with no manual Python setup required. Keep an internet connection during installation and first launch.

## Tech Stack

Built with **Python 3.10+**, **FastAPI**, **SQLite**, **React 19**, **FFmpeg**, and Playwright-compatible browser automation (system Chrome/CDP, [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright), Fingerprint Chromium, or **AdsPower Local API**), plus an optional local read-only **MCP Server** built on the official MCP Python SDK (`app/agent/mcp_server.py`).

## Disclaimer

This project is intended for technical learning and compliant content management. It does not provide accounts, cookies, proxies, or platform data. Please comply with platform rules, local laws, copyright, and privacy regulations.

## License

This project is released under a **Source-Available** custom license (see LICENSE), not a standard OSI open-source license:

- **Personal Non-Commercial Use**: Free to download, run, study, and use personally without prior approval.
- **Commercial Use (No License Fee, Written Confirmation Required)**: Enterprises, teams, studios, and MCNs may use CreatorHub internally **at no license fee**, provided written confirmation is completed with the author via GitHub Issues or the author's WeChat listed in README.md (stating the organization and use case).
- **Restrictions**: Without explicit prior written permission, you may not sell, redistribute for a fee, rebrand/white-label by removing copyright notices, or wrap this project (source, installers, or derivatives) into a commercial SaaS or paid managed service.
- **Warranty Disclaimer**: Provided "AS IS" without commercial SLA, support guarantees, or liability.
