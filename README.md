# MetaPlot Studio

MetaPlot Studio 是面向科研绘图、表格制作、套件组合、Skills、教程和 Codex 对话的 Windows 桌面工作台。

**安装程序公开下载，首次使用仍需要发布者为当前设备签发授权。** 如果尚未取得授权，请先联系向你分享本页面的人。

## 下载

[下载 MetaPlot Studio 0.2.7 · Windows x64 安装程序](https://github.com/lidong118/MetaPlot-Studio-Downloads/releases/download/v0.2.7/MetaPlot-Studio-0.2.7-x64-Setup.exe)　·　[查看 0.2.7 发布说明](https://github.com/lidong118/MetaPlot-Studio-Downloads/releases/tag/v0.2.7)

安装包约 2.09 GB，请预留至少 10 GB 可用空间。请选择文件名以 `Setup.exe` 结尾的安装程序。GitHub 自动生成的 Source code 压缩包仅包含下载说明。

## 激活

1. 在准备长期使用的电脑上安装并启动 MetaPlot Studio。
2. 点击 **复制设备码**，将以 `MP1.` 开头的完整内容私发给发布者。设备短编号仅供双方核对。
3. 收到专属的 `.mplicense` 文件后，点击 **导入授权文件**。首次打开需要校验和解压资料，请等待完成。

请勿公开设备码或授权文件。激活时无需提供账号密码、API Key 或研究资料。授权与设备、Windows 用户和本地密钥绑定，更换电脑、重装系统或清空应用数据后可能需要重新申请。

激活后可离线打开工作台。使用 Codex 对话时需自行登录并连接网络。

## 客户端更新

0.2.7 已内置本公开下载仓库的软件更新地址。客户端启动时和运行期间每五分钟检查一次，发现新版后显示提醒。点击下载后，客户端优先使用 NSIS blockmap 差分下载。缓存缺失或差分校验失败时会自动回退完整安装。下载完成后点击 **重启并更新**。

已经授权的用户更新时沿用本机授权、项目、对话、教程和个人数据，不需要重新授权。0.2.6 用户需要先手动安装一次 0.2.7，之后可在客户端内更新后续版本。

## 核对下载文件

当前安装程序未使用 Windows 代码签名证书。可在安装程序所在文件夹打开 PowerShell，运行下方命令，比对输出与本版 SHA-256 值。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\MetaPlot-Studio-0.2.7-x64-Setup.exe'
```

```text
46602ea9dfa14ff991aaeec9773563c577570004a1c09025bf48f12a0825d252
```

请勿把设备授权文件、发布者密钥或个人研究资料上传到公开仓库。
