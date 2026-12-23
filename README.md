# MetaPlot Studio

MetaPlot Studio 是面向科研绘图、表格制作与 Meta 分析教学的 Windows 桌面工作台。

**安装程序可公开下载。首次使用需要发布者为当前设备签发授权。** 如果尚未取得授权，请先联系向你分享本页面的人。

## 下载

[下载 MetaPlot Studio 0.2.6 · Windows x64 安装程序](https://github.com/lidong118/MetaPlot-Studio-Downloads/releases/download/v0.2.6/MetaPlot-Studio-0.2.6-x64-Setup.exe)　·　[查看发布说明](https://github.com/lidong118/MetaPlot-Studio-Downloads/releases/latest)

安装包约 2.09 GB，请预留至少 10 GB 可用空间。请选择文件名以 `Setup.exe` 结尾的安装程序。GitHub 自动生成的 Source code 压缩包仅包含下载说明。

## 激活

1. 在准备长期使用的电脑上安装并启动 MetaPlot Studio。
2. 点击 **复制设备码**，将以 `MP1.` 开头的完整内容私发给发布者。设备短编号仅供双方核对。
3. 收到专属的 `.mplicense` 文件后，点击 **导入授权文件**。首次打开需要校验和解压资料，请等待完成。

请勿公开设备码或授权文件。激活时无需提供账号密码、API Key 或研究资料。授权与设备、Windows 用户和本地密钥绑定，更换电脑、重装系统或清空应用数据后可能需要重新申请。

激活后可离线打开工作台。使用 Codex 对话时需自行登录并连接网络。

## 核对下载文件

当前安装程序未使用 Windows 代码签名证书。可在安装程序所在文件夹打开 PowerShell，运行下方命令，比对输出与本版 SHA-256 值。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\MetaPlot-Studio-0.2.6-x64-Setup.exe'
```

```text
7264abc46329492d5ac7ccb965f034fd14a7b7e16911fdb3f0310437b80a7cc4
```
