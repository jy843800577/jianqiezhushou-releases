# 剪切助手发布通道

本仓库仅用于托管安装包与已签名（Ed25519 + SHA-256）的二进制更新包，不含源码。

## 最新版本

- 最新安装包与更新包：<https://github.com/jy843800577/jianqiezhushou-releases/releases/latest>（当前 v2.2.5）
- 应用内在线更新默认走自有 HTTPS 更新服务器（`https://101.200.175.222/jqzs/latest.json`），本仓库同时同步最新安装包与热更新包，作为备用发布/手动下载通道。
- 新版本会同时同步 GitHub 与自有服务器；自有服务器每日自动清理旧安装包，只保留最新 3 个版本。
- 若新版本涉及运行环境或系统组件改动、无法自动热更新，应用内会弹出清晰提示框并给出下载页面/链接，下载完整安装包覆盖安装即可，历史记录、分组和设置都会保留。
- 旧版本 Release 已清理，避免下载到过期版本。

## v2.2.5 文件校验（SHA-256）

- `JianQieZhuShou-Setup-v2.2.5-win-x64.exe`：`223df6805c20d697b0483419c15323f34d3467885c9af304048a4708995fa2b9`
- `app.asar.zip`：`75d967fd1f214cf19c97ba60dd8b494a679d29715124134328dbd5ae9ea021da`
- `latest.json`：`2f04261d8cd6b4ed70bfc2aad4bf97305287a83d3027a5cfc5e7d0f86eee5503`