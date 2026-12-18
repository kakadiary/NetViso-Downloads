# Netviso（网络透镜）安卓版下载

网络透镜 · 看清你的网络

这里提供 Netviso 安卓公测版安装包、校验文件和更新说明。应用源码不在此仓库公开。

## 下载

当前 GitHub 下载版本为 **v0.9 build 1（公测版）**，包名 `com.kaka.netviso`。

- [GitHub 下载页](https://github.com/kakadiary/NetViso-Downloads/releases/tag/android-v0.9-build1)。在附件（Assets）中下载 `Netviso-0.9-build1-android.apk`、`SHA256SUMS` 和「安装必读」。
- [夸克网盘镜像](https://pan.quark.cn/s/f668cac4a6b7?pwd=GtRm)，提取码：`GtRm`。
- [百度网盘镜像](https://pan.baidu.com/s/1yh5OgoWZhq19_4xP9nVZkQ?pwd=58PB)，提取码：`58PB`。镜像版本以网盘页面为准。下文校验值对应 GitHub 上的 v0.9 build 1 APK。

## QQ 交流群

群号：**1047103574**。欢迎交流使用体验、反馈问题和建议。

## 安装与覆盖升级

适用 Android 10 及以上。下载 APK 后点开安装，按系统提示允许当前浏览器或文件管理器安装应用。

已安装此前正式公测包（包名 `com.kaka.netviso`）的用户，请直接覆盖更新，保留本地检测记录和设置。v0.9 build 1 与 v0.8.0 build 6 使用相同签名证书。不要先卸载，卸载会删除本地数据；如提示签名冲突，请先核对原应用的来源，不要通过卸载强行升级。已安装更高版本的用户请勿降级。

开发包 `com.kaka.netviso.dev` 与公测包可以共存，检测记录和设置不互通。

本版安装后桌面名称为「Netviso」。

## 本版更新

- **DNS 解析测试**：通过域名查询 IPv4 和 IPv6 地址，支持识别疑似占位地址。
- **DNS 延时对比测试**：支持自定义 DNS 和测试域名，对比多台 DNS 的查询成功率和延时，自动生成排名。
- **DNS 测试历史**：支持按天折叠，查看每轮查询结果及各台 DNS 的表现。

- 优化 NAT 检测过程，增加异常超时自动复测机制。
- 优化检测记录的展示方式和交互体验。
- 大幅优化应用启动速度和操作流畅度。
- 修复了若干已知问题。

## 文件校验

GitHub v0.9 build 1 APK 的 SHA-256

```text
5c3f53afce38045a1ab108f743f2f9f92ecc475c3c10a0b8e0865f2789cdadd9  Netviso-0.9-build1-android.apk
```

将 APK 与 `SHA256SUMS` 下载到同一目录后，可在 macOS 终端运行：

```sh
shasum -a 256 -c SHA256SUMS
```

Linux 使用 `sha256sum -c SHA256SUMS`。Windows PowerShell 使用以下命令，将输出与上面的值逐字比较：

```powershell
Get-FileHash .\Netviso-0.9-build1-android.apk -Algorithm SHA256
```

签名证书 SHA-256（与文件校验值不同）：

```text
1c57848b1a7113f6412696d5ce61cd3b2a3dd986f1c293e0aa1ede32ec718b5c
```
