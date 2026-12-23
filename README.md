# 嗷嗷衣橱 · Mac 版

用照片整理衣物、组合穿搭，或在试衣镜里试穿。首次打开会创建「我的衣橱」和「男士衣橱」，分别配有浅木和胡桃木实景。两边的衣物和品牌列表都从空白开始。

**[下载嗷嗷衣橱 1.1.0（164）Mac 公证版](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-164/OOTD-1.1.0-164-Mac-Notarized.zip)**　·　[发布说明](https://github.com/Jiaranbb/ootd/releases/tag/v1.1.0-164)　·　[SHA-256 校验文件](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-164/OOTD-1.1.0-164-Mac-Notarized.zip.sha256.txt)

适用于配备 Apple 芯片且运行 macOS 26.0 或更高版本的 Mac。安装包已使用 Developer ID 签名并通过 Apple 公证。本仓库仅提供 Mac 下载。

## 安装

1. 点击上方下载链接，解压文件名以 `Mac-Notarized.zip` 结尾的压缩包。
2. 将「嗷嗷衣橱」拖进「应用程序」文件夹。
3. 从「应用程序」打开「嗷嗷衣橱」，按系统提示确认打开。

如果在 Releases 页面下载，请选带有 `Mac-Notarized` 的应用压缩包。GitHub 自动生成的 `Source code` 压缩包仅含本仓库的说明文件。

## 获取更新

当前版本需要手动更新。登录 GitHub 后，在本仓库右上方选择 **Watch → Custom → Releases** 并保存，即可订阅新版本通知。也可以直接查看[最新发布页](https://github.com/Jiaranbb/ootd/releases/latest)。

更新前请保存当前编辑并退出「嗷嗷衣橱」。下载并解压新版，用它替换「应用程序」中的旧版，保留原有衣橱数据。

## 数据与隐私

- 安装包包含默认分类、内置模特和实景素材，不预装私人衣物、搭配、试穿记录或个人服务密钥。
- 已有用户的衣橱和自定义分类会保留。恢复备份、导入数据或使用 iCloud 同步可能带回已有记录。
- 使用 AI 试穿或 AI 平铺时，所选图片和相关提示会交给你配置的生成服务处理。查询天气时，地点或坐标会发给天气服务。

## 可选的完整性检查

将安装包与校验文件保存到同一文件夹，在该文件夹的终端里运行以下命令。

```sh
shasum -a 256 -c OOTD-1.1.0-164-Mac-Notarized.zip.sha256.txt
```
