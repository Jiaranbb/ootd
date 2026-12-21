# 嗷嗷衣橱 1.1.0（161）

[下载本次发布的安装包和校验清单](https://github.com/Jiaranbb/ootd/releases/tag/v1.1.0-161)

| 设备 | 安装包 |
| --- | --- |
| Apple 芯片 Mac | [Mac Catalyst ZIP](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-161/OOTD-1.1.0-161-Mac.zip) |
| iPhone 和 iPad | [通用 IPA](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-161/OOTD-1.1.0-161-iPhone-iPad.ipa) |

两包均使用 Apple 开发签名，安装受证书、描述文件和设备注册范围限制。签名中含开发者和已注册设备标识，请保持仓库私有。移动端描述文件有效期至 2027 年 11 月 10 日，Mac 端至 2027 年 12 月 10 日，证书可能提前失效。

## 试衣镜默认模特

女士衣橱默认使用新棚拍女模，男士衣橱默认使用黑毛衣男模。两张照片均为 1728 × 2304。新包不包含旧版的三张模特照片。已有衣橱仍优先使用用户自行选定的模特。

## 数据范围

- 全新安装从空衣橱开始。包内不含预装衣橱、示例衣物照片、单品、搭配、日记、身体尺寸记录、试穿历史、个人配置或备份。示例导入入口会提示包内没有示例，随后返回，不创建衣橱。
- 保留系统实景、内置模特、基础分类和货币表。部分实景衣物是参考衣物款式绘制的固定界面素材。
- 沿用原应用标识及 iCloud 容器。覆盖安装不会主动清空已有衣橱。手动同步、恢复备份或导入仍可带回个人数据。
- 使用 AI 试穿或 AI 平铺时，所选图片和相关提示会交给配置的生成服务处理。使用天气查询时，地点或坐标会发给天气服务。

## 核对下载文件

将两个安装包和 [SHA256SUMS.txt](https://github.com/Jiaranbb/ootd/releases/download/v1.1.0-161/SHA256SUMS.txt) 保存在同一目录，在该目录执行以下命令。

```sh
shasum -a 256 -c SHA256SUMS.txt
```
