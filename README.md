# Antigravity 简体中文汉化补丁构建器 | Chinese Localization Patch Builder (2.37.0)

适用于 Google Antigravity 2.37.0 桌面客户端的非官方简体中文汉化补丁。仓库提供本地构建器和翻译源码：在你自己安装的 Antigravity 上生成并应用补丁，不分发 Google 的原始程序文件。

Unofficial Simplified Chinese (zh-CN) localization patch builder for the Google Antigravity desktop app, version 2.37.0. It patches a locally installed copy and does not redistribute Google's application binaries.

**关键词 / Keywords:** Antigravity 中文, Antigravity 汉化, Antigravity Chinese localization, Google Antigravity Chinese translation, Simplified Chinese, zh-CN language patch, Antigravity 2.37.0.

## 使用 / Usage

1. 安装 Node.js 18.18 或更高版本 / Install Node.js 18.18 or newer.
2. 退出 Antigravity / Quit Antigravity.
3. 在仓库目录运行 `npm run now` / Run `npm run now` in this repository.
4. 使用 `--locale zh-cn` 启动 Antigravity / Launch Antigravity with `--locale zh-cn`.

构建器仅支持 2.37.0：会核验本机 `app.asar` 内的版本，不匹配时停止且不修改客户端。安装前会创建或复用原版归档备份。

The builder supports only 2.37.0 and checks the installed `app.asar` version first. On a version mismatch it stops without modifying the client. It creates or reuses a backup of the original archive before installation.

## 来源与许可 / Source and license

翻译源码来自 [antigravity-cn-community/Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) v2.37.0，针对 2.37.0 客户端。本仓库不包含预构建 `app.asar` 或 Google Antigravity 程序文件。

Localization source is adapted from [antigravity-cn-community/Antigravity-Chinese-Localization](https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization) v2.37.0 for the 2.37.0 client. This repository does not contain a prebuilt `app.asar` or Google Antigravity application files.

这是社区项目，与 Google 无关，也不是 Google 官方发行版。上游项目采用 MIT 许可证，详见 `LICENSE`。

This is an unofficial community project and is not affiliated with Google. The upstream project is MIT-licensed; see `LICENSE`.
