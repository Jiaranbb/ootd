# <img src="assets/icon.png" width="36" height="36" alt=""> 嗷嗷衣橱 · OOTD for Mac

[![Mac 版 1.1.2（180）](https://img.shields.io/badge/Mac-1.1.2%20%28180%29-A65D32?style=flat-square&logo=apple&logoColor=white)](https://github.com/Jiaranbb/ootd/releases/tag/v1.1.2-180)
![Apple Silicon](https://img.shields.io/badge/Apple-Silicon-222222?style=flat-square)
![macOS 26.0+](https://img.shields.io/badge/macOS-26.0%2B-555555?style=flat-square)
[![WeChat](https://img.shields.io/badge/WeChat-evadebot-07C160?style=flat-square&logo=wechat&logoColor=white)](#关于作者)
[![X](https://img.shields.io/badge/X-%40_jiaran-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/_jiaran)

**[下载 Mac 版（DMG）](https://github.com/Jiaranbb/ootd/releases/download/v1.1.2-180/OOTD-1.1.2-180-Mac.dmg)** · **[官网演示](https://c.aoao.ai/ootd/#demo)** · [安装与更新](#安装与更新) · [问题反馈](https://github.com/Jiaranbb/ootd/issues) · [English](README.en.md)

**嗷嗷衣橱是一款 Mac 衣橱管理应用，帮你用照片整理衣物、用 AI 试穿搭配、用日历记录每天穿什么。**

**小红书实机视频讲解** · [向 AI 许愿后，我终于拥有了梦中情橱](https://xhslink.com/o/A30BqJxScFL)

> **嗷嗷衣橱完全免费。** 使用 AI 试穿和 AI 抠图需要填入自己的 API 密钥（仅存于本地）。
>
> 目前我推荐谷歌的 **Nano Banana 3** 模型，效果最好。[按谷歌标准定价](https://aistudio.google.com/docs/pricing#gemini-nano-banana-3)，1K 图片输出费为每张 **0.0336 美元**，2K 为每张 **0.0504 美元**。
>
> 订阅了 Google AI Pro 或 Ultra 的朋友，记得去[领取每月赠送的 API 额度](https://developers.google.com/profile/help/benefits?hl=zh-cn)！我日常用这些额度就够了。

[![实景衣帽间演示，滑过衣架逐件翻看，再拉开首饰柜挑选配饰。点击查看官网高清演示。](assets/wardrobe.webp)](https://c.aoao.ai/ootd/#demo)

[实景衣橱](https://c.aoao.ai/ootd/media/wardrobe.mp4) · [试衣镜：上身换装](https://c.aoao.ai/ootd/media/mirror.mp4) · [搭配 & OOTD](https://c.aoao.ai/ootd/media/looks.mp4) · [一键抠图](https://c.aoao.ai/ootd/media/extract.mp4)

## 所见即所得

<table>
  <tr>
    <th align="center" width="33%"><a href="https://c.aoao.ai/ootd/media/room.mp4">实景衣帽间</a></th>
    <th align="center" width="33%"><a href="https://c.aoao.ai/ootd/media/rack.mp4">滑动衣架，逐件翻看</a></th>
    <th align="center" width="33%"><a href="https://c.aoao.ai/ootd/media/jewelry.mp4">拉开首饰柜，分格挑选</a></th>
  </tr>
  <tr>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/room.mp4"><img src="assets/room.webp" alt="鼠标划过衣帽间，挂衣区、试衣镜和抽屉依次高亮"></a></td>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/rack.mp4"><img src="assets/rack.webp" alt="从左到右连续翻看挂在衣架上的衣物"></a></td>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/jewelry.mp4"><img src="assets/jewelry.webp" alt="在首饰柜里挑选项链、耳环和墨镜"></a></td>
  </tr>
</table>

## 轻松整理平铺图

<table>
  <tr>
    <th align="center" width="33%"><a href="https://c.aoao.ai/ootd/media/flat-sweater.mp4">穿搭照，AI 生成平铺图</a></th>
    <th align="center" width="33%"><a href="https://c.aoao.ai/ootd/media/flat-coat.mp4">挂拍照，AI 生成平铺图</a></th>
    <th align="center" width="33%"><a href="https://c.aoao.ai/ootd/media/auto-blouse.mp4">白底白衣，自动抠图</a></th>
  </tr>
  <tr>
    <td colspan="3"><a href="https://c.aoao.ai/ootd/#cutout"><img src="assets/flat-lay.webp" alt="从穿搭照里取出粉毛衣 · 将挂拍的白外套整理成平铺图 · 自动去掉白色上衣的浅色背景，保留荷叶边"></a></td>
  </tr>
</table>

## 一键试穿，记录每日穿搭

<table>
  <tr>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/media/try-on.mp4">试衣镜，一键试穿</a></th>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/media/outfit.mp4">一键生成 OOTD 海报</a></th>
  </tr>
  <tr>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/try-on.mp4"><img src="assets/try-on.webp" alt="在试衣镜里连续试穿六套搭配"></a></td>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/outfit.mp4"><img src="assets/outfit.webp" alt="把试穿照和整套单品排成海报"></a></td>
  </tr>
  <tr>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/media/diary.mp4">日历日记，按日期回看穿搭</a></th>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/media/collection.mp4">查看搭配和单品明细</a></th>
  </tr>
  <tr>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/diary.mp4"><img src="assets/diary.webp" alt="从实景衣橱进入日历，翻看不同日期的搭配和照片"></a></td>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/collection.mp4"><img src="assets/collection.webp" alt="从实景衣橱进入搭配列表，查看整套穿搭里的每件单品"></a></td>
  </tr>
</table>

## 更多更好用

<table>
  <tr>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/media/fit-outline.mp4">更准确的上身效果</a></th>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/#extras">衣橱统计</a></th>
  </tr>
  <tr>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/fit-outline.mp4"><img src="assets/fit-outline.webp" alt="微调时对照实穿参考图，查看袖长和下摆轮廓"></a></td>
    <td align="center"><a href="https://c.aoao.ai/ootd/#extras"><img src="assets/stats.png" alt="示例数据，查看衣物数量、穿搭记录、本月新增和单次穿着成本"></a></td>
  </tr>
  <tr>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/media/mens-room.mp4">男士专属衣橱适配</a></th>
    <th align="center" width="50%"><a href="https://c.aoao.ai/ootd/#extras">功能愿望清单</a></th>
  </tr>
  <tr>
    <td align="center"><a href="https://c.aoao.ai/ootd/media/mens-room.mp4"><img src="assets/mens-room.webp" alt="胡桃木男士衣橱全景，挂衣区、配饰台和户外装备"></a></td>
    <td align="center"><a href="https://c.aoao.ai/ootd/#extras"><img src="assets/wishes.png" alt="计划中的功能，今天穿什么、首饰试穿、香水柜、旅行打包清单、胶囊衣橱、换季收纳、一周穿搭计划、配色推荐、购物心愿单、洗护提醒、穿搭周报、一衣多穿、穿搭灵感板"></a></td>
  </tr>
</table>

## 常见问题

**支持哪些设备？**

目前开放 Mac 版下载，支持 Apple 芯片和 macOS 26.0 及以上版本。iPhone、iPad 版暂未开放下载。

**手机上也能逛实景衣橱吗？**

实景衣橱与试衣镜在 Mac 和 iPad 上提供。iPhone 使用适合竖屏的衣柜列表和穿搭日历。

**能给家人单独建衣橱吗？**

可以。在「衣橱管理」里新建衣橱，分别整理每个人的衣物和搭配。

**可以在不同设备间同步吗？**

可以。各设备登录同一 Apple 账户，在「设置」里打开「iCloud 同步」。首次同步前，建议先分别备份各台设备的衣橱。

## 安装与更新

**[下载嗷嗷衣橱 1.1.2（180）](https://github.com/Jiaranbb/ootd/releases/download/v1.1.2-180/OOTD-1.1.2-180-Mac.dmg)** · [发布说明](https://github.com/Jiaranbb/ootd/releases/tag/v1.1.2-180) · [SHA-256 校验文件](https://github.com/Jiaranbb/ootd/releases/download/v1.1.2-180/OOTD-1.1.2-180-Mac.dmg.sha256.txt)

需要配备 **Apple 芯片** 且运行 **macOS 26.0 或更高版本** 的 Mac。安装包已使用 Developer ID 签名并通过 Apple 公证。iPhone 和 iPad 版暂未开放下载。

1. 双击打开 `OOTD-1.1.2-180-Mac.dmg`，将「嗷嗷衣橱」拖到「应用程序」文件夹。
2. 等待拷贝完成，推出磁盘映像，从「应用程序」打开「嗷嗷衣橱」。
3. 第一次打开时，选浅木色的「我的衣橱」或胡桃木色的「男士衣橱」，添加第一件衣服的照片。

<details>
<summary>已经装过，怎么升级？</summary>

- **GitHub 版 1.1.1（166）起**，保存编辑后重新打开应用，选择「立即更新」或「稍后提醒」。也可前往「设置 → 检查更新」。应用会验证签名、安装更新并重新打开。
- **1.1.0（164）及更早版本**，保存编辑并退出，按上面的步骤安装，提示时选择「替换」。请保留原有衣橱数据目录。

更新只替换应用，保留衣橱、照片和偏好设置。检查更新时不会上传衣物、照片或服务密钥。

</details>

<details>
<summary>下载哪个文件？如何校验安装包？</summary>

手动安装只需 DMG。发布页的 ZIP 和 `appcast.xml` 供应用自动更新使用。需要校验时，将 DMG 和 [SHA-256 校验文件](https://github.com/Jiaranbb/ootd/releases/download/v1.1.2-180/OOTD-1.1.2-180-Mac.dmg.sha256.txt) 放在同一文件夹，在该目录运行以下命令。

```sh
shasum -a 256 -c OOTD-1.1.2-180-Mac.dmg.sha256.txt
```

</details>

## 数据与隐私

- **演示里的衣服会一起安装吗？** 新衣橱的衣物和品牌列表都是空的。安装包包含默认分类、内置模特和实景素材，不含私人衣物、穿搭、试穿记录或个人服务密钥。
- **原来的衣橱还在吗？** 已有衣橱和自定义分类会保留。恢复备份、导入数据或使用 iCloud 同步可能带回已有记录。
- **哪些内容会发到外部服务？** AI 试穿和 AI 平铺需要配置生成服务，所选图片和相关提示会交给该服务处理。查询天气时，地点或坐标会发送给天气服务。

## 关于作者

<a href="https://c.aoao.ai/"><img src="assets/jiaran.png" width="101" alt="Jiaran"></a>

**[嘉然 Jiaran](https://c.aoao.ai/)** · 公众号「嘉然学习笔记」 · 微信 `evadebot` · [X @_jiaran](https://x.com/_jiaran) · [小红书](https://xhslink.cn/o/AHiKszotefc) · [GitHub](https://github.com/Jiaranbb) · [contact@aoao.ai](mailto:contact@aoao.ai)

如果你喜欢嗷嗷衣橱，想支持我，给[这条小红书视频](https://xhslink.com/o/A30BqJxScFL)来个三连就好啦。**点赞、收藏、评论**，谢谢你！

在「设置 → 联系作者」里可以给嘉然写邮件，自行选择是否附上应用与系统版本，确认后再发送。

想把几张衣服照片做成一个能分享的互动衣橱？试试 [real-closet · 沉浸式实景衣橱](https://github.com/Jiaranbb/real-closet)。
