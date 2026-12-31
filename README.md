# Netviso（网络透镜）安卓版下载

网络透镜 · 看清你的网络

这里提供 Netviso 安卓公测版安装包、校验文件和更新说明。应用源码不在此仓库公开。

## 下载

**[下载 Netviso v0.9 build 3 安卓公测版 APK](https://github.com/kakadiary/NetViso-Downloads/releases/download/android-v0.9-build3/Netviso-0.9-build3-android.apk)** · 2026 年 12 月 31 日 · Android 10 及以上

[GitHub 发布页](https://github.com/kakadiary/NetViso-Downloads/releases/tag/android-v0.9-build3) · [安装必读](https://github.com/kakadiary/NetViso-Downloads/releases/download/android-v0.9-build3/Install-Readme.txt) · [SHA256SUMS](https://github.com/kakadiary/NetViso-Downloads/releases/download/android-v0.9-build3/SHA256SUMS)

网盘镜像可能稍晚更新，请先核对文件名和版本。下方校验值对应 GitHub 上的 `Netviso-0.9-build3-android.apk`。

- [夸克网盘镜像](https://pan.quark.cn/s/f668cac4a6b7?pwd=GtRm)，提取码 `GtRm`。
- [百度网盘镜像](https://pan.baidu.com/s/1yh5OgoWZhq19_4xP9nVZkQ?pwd=58PB)，提取码 `58PB`。

## QQ 交流群

群号 **1047103574**。欢迎交流使用体验、反馈问题和建议。

## 安装与覆盖升级

支持 Android 10 及以上。已安装公测版的用户请直接覆盖更新，保留原有设置和检测记录。不要先卸载，卸载会删除本地数据。若提示签名冲突，请先核对原应用的来源。已安装更高版本的用户请勿降级。

下载 APK 后点开安装，按系统提示操作。桌面名称为「Netviso」，包名 `com.kaka.netviso`，签名证书与 v0.9 build 1 相同。开发包 `com.kaka.netviso.dev` 可以和公测包共存，记录和设置不互通。

在 Android 13 及以上系统，展开蜂窝网络详情时会读取基本电话状态，用于显示 4G、5G 等接入制式。应用不读取手机号或设备标识。

## 本版更新

- **首页动画**。检测时地球缓慢自转。2026 年 12 月 31 日至 2027 年 1 月 3 日，首页会点亮「2027」，完成检测后还有礼花。
- **检测过程**。点结果页右上角可查看每一步的请求和回复，还能导出脱敏报告。
- **网络信息**。展开连接详情可查看 Wi-Fi 信息或蜂窝网络制式、数据线路和流量节省状态。开启 VPN 后，结果页会提示本次检测使用的网络路径。
- **切换网络**。首页会清除上个网络的实时结果，已保存的报告仍可在历史中查看。
- **DNS 测试**。延时对比增加了服务商图标。回看新记录时，能看出测试当时的系统 DNS。解析结果页也加大了标签与地址的间距。
- **记录保存**。NAT 或 DNS 对比记录保存失败时会提示你，本次结果仍可查看。
- **数据恢复**。修复了记录编号重复时可能误删其他记录的问题。遇到损坏数据时，可先备份再修复。

## 文件校验

GitHub v0.9 build 3 APK 的 SHA-256

```text
05ec2c2c2186e23ff4065f017b69a126c2a3ab2ec480eabd35e301982b4bd4ce  Netviso-0.9-build3-android.apk
```

将 APK 与 `SHA256SUMS` 下载到同一目录后，可在 macOS 终端运行下方命令。

```sh
shasum -a 256 -c SHA256SUMS
```

Linux 使用 `sha256sum -c SHA256SUMS`。Windows PowerShell 使用以下命令，将输出与上面的值逐字比较。

```powershell
Get-FileHash .\Netviso-0.9-build3-android.apk -Algorithm SHA256
```

签名证书 SHA-256（与文件校验值不同）

```text
1c57848b1a7113f6412696d5ce61cd3b2a3dd986f1c293e0aa1ede32ec718b5c
```
