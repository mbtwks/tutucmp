<div align="center">

<img src="assets/favicon.png" width="48" alt="">

# 图图比较

在 Windows 上按画面查找重复和相似的照片、视频。文件留在本机。

**[下载 Windows 版（官网）](https://tt.ewtec.cn/)** · [GitHub Releases](https://github.com/mbtwks/tutucmp/releases/latest) · [更新日志](CHANGELOG.md) · [使用手册](https://tt.ewtec.cn/m.html) · [界面开发笔记](docs/boyo.md) · [English](README.en.md)

Built with [Boyo](https://github.com/mbtwks/boyo) · C++ · XML

</div>

![图图比较 — 结果列表及左右预览](assets/snapv2.png)

## 哪一张值得留下？

手机原图、聊天里转存的压缩图、备份盘上改过名的副本，可能都拍的是同一个瞬间。把这几个目录拖进图图比较，就能按画面找出候选文件，再放大查看细节，决定保留哪一份。

1. **选目录。** 拖入一个或多个文件夹。第一次可以只选两个小目录，方便熟悉结果列表。
2. **开始查找。** 可只查图片、只查视频，或一起查。默认最低相似度为 85%。如果连拍照片也被列进来，可以提高阈值再试。
3. **核对后整理。** 左右并排查看，切换到 1:1 检查清晰度。组内可按分辨率、时间或大小辅助勾选。勾选不会删除文件，执行前建议开启删除和移动确认。

**视频为什么看起来相似？** 图图比较按预览帧比对视频。如果一批视频共用片头，可以在设置中把取帧位置移到片头之后再查。相同的一帧无法证明两段视频全程相同。

再次扫描同一批目录时，程序可复用本地索引。更多操作见[使用手册](https://tt.ewtec.cn/m.html)。

## 选哪个版本？

三个版本共用一个安装包，按注册授权开放功能。

| 使用场景 | 对应版本 |
| --- | --- |
| 比较图片和视频、分组浏览、智能勾选、在配对列表整理文件 | 标准版起 |
| 拿一张样图查找副本、定向比较目录、批量改名、移动到指定目录 | 专业版起 |
| 直接在分组内删除或移动文件、将列表或分组导出为 CSV | 旗舰版 |

[查看官网完整对照表](https://tt.ewtec.cn/#editions) · [下载安装包](https://tt.ewtec.cn/)

## 图图比较的界面如何用 Boyo 实现？

从文件夹列表切到分组结果，再切换浅色或深色主题，这些界面都由 [Boyo](https://github.com/mbtwks/boyo) 绘制。它是面向 Windows 桌面应用的 C++ 自绘 UI 引擎。图图比较用 XML 描述控件和布局，用 C++ 把扫描结果绑定到列表、响应选择并更新预览。

[从图图比较的三个界面细节看 Boyo](docs/boyo.md) · [查看 Boyo 示例源码](https://github.com/mbtwks/boyo/tree/main/examples/boyoshowcase) · [下载示例程序](https://github.com/mbtwks/boyo/releases)

## 反馈与授权

欢迎通过本仓库的 Issues 报告问题或提出建议。请注明软件版本、Windows 版本、复现步骤和预期结果。公开截图前请遮挡私人照片、完整路径和注册信息。

本仓库用于展示图图比较和提供使用说明，安装包通过官网和 GitHub Releases 分发。产品、图标和截图的权利归各自权利人所有。Boyo 的 [MIT 许可](https://github.com/mbtwks/boyo/blob/main/LICENSE) 适用于该库，不授权分发图图比较。
