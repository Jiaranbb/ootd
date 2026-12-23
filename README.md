# 嗷嗷衣橱 1.1.0（164）

[下载本次发布的安装包和校验清单](https://github.com/Jiaranbb/ootd/releases/tag/v1.1.0-164)

| 设备 | 安装包 |
| --- | --- |
| Apple 芯片 Mac（macOS 26.0 或更高版本） | [已公证 Mac ZIP](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-164/OOTD-1.1.0-164-Mac-Notarized.zip) |
| iPhone 和 iPad | [通用 IPA](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-164/OOTD-1.1.0-164-iPhone-iPad.ipa) |

Mac 版使用 Developer ID 签名，已通过 Apple 公证并附带公证票据。请下载文件名以「Mac-Notarized.zip」结尾的版本，解压后将「嗷嗷衣橱」拖到「应用程序」。同一发布页保留的「Mac.zip」是旧开发签名包。

iPhone、iPad 的通用 IPA 仍使用 Apple 开发签名，安装受证书、描述文件和设备注册范围限制。开发签名包包含开发者和已注册设备标识，请保持仓库私有。

## 首次打开

首次进入「我的衣橱」。两个衣橱均无预设品牌、衣物或美妆分类。

| 默认衣橱 | 一级分类 | 二级分类 | 实景 |
| --- | ---: | ---: | --- |
| 我的衣橱 | 10 | 41 | 经典浅木 |
| 男士衣橱 | 8 | 32 | 胡桃木 |

「我的衣橱」在外套下保留「休闲外套」与「皮草」，「毛衫针织」归入上装。男士外套保留「夹克」。已有用户沿用原衣橱、分类和品牌。用「系统默认」新建衣橱时会按所选实景加载分类，之后更换实景不会重置分类。

## 试衣镜默认模特

「我的衣橱」默认使用棚拍女模，男士衣橱默认使用黑毛衣男模。两张照片均为 1728 × 2304。新包不包含旧版的三张模特照片。已有衣橱仍优先使用用户自行选定的模特。

## 数据范围

- 全新安装从空衣橱开始。包内不含个人衣橱数据、示例衣物照片、单品、搭配、日记、身体尺寸记录、试穿历史、个人配置或备份。示例导入入口会提示包内没有示例，随后返回，不创建衣橱。
- 保留系统实景、内置模特、基础分类和货币表。部分实景衣物是参考衣物款式绘制的固定界面素材。
- 沿用原应用标识及 iCloud 容器。覆盖安装不会主动清空已有衣橱。手动同步、恢复备份或导入仍可带回个人数据。
- 使用 AI 试穿或 AI 平铺时，所选图片和相关提示会交给配置的生成服务处理。使用天气查询时，地点或坐标会发给天气服务。

## 核对下载文件

Mac 版请将公证包和[专用校验文件](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-164/OOTD-1.1.0-164-Mac-Notarized.zip.sha256.txt)保存在同一目录，在该目录执行以下命令。

```sh
shasum -a 256 -c OOTD-1.1.0-164-Mac-Notarized.zip.sha256.txt
```

[原校验清单](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-164/SHA256SUMS.txt)适用于 iPhone、iPad 的通用 IPA 和保留的 Mac 开发签名包。
