[返回图图比较](../README.md) · [Boyo 源码](https://github.com/mbtwks/boyo)

# 从图图比较的结果页看 Boyo

在[主窗口截图](../assets/snapv2.png)里，用户先选择目录，再查看相似文件，最后放大核对。下面按这个顺序介绍三个可以复用到其他 Windows 工具里的界面做法。

## 1. 给目录、配对结果和分组结果各留一个视图

目录列表只需要表达扫描范围。配对列表要让用户逐对比较，分组列表则要表达一组文件之间的关系。图图比较分别使用两个 ListView 和一个 GroupListView。以下为保留实际控件名的简化示意，省略了容器和样式。

```xml
<ListView name="folderlistview" />
<ListView name="filelistview" />
<GroupListView name="filegrouplistview" />
```

在 XML 里调整布局时，比较算法无需跟着变化。可以从 [Boyo 布局指南](https://github.com/mbtwks/boyo/blob/main/docs/layouts.md) 了解容器如何分配空间。

## 2. 滚动时让列表行跟上数据

快速滚动结果时，同一个行视图可能先后显示两张照片。Boyo 的 `setOnCreateItemView` 负责创建行，`setOnBindItemView` 负责填入当前记录。绑定时应同时更新文件名、选中状态和缩略图占位，否则新文件名旁可能短暂出现上一张照片。

一个实用的练习是让某条记录缺少缩略图，然后来回滚动。检查这一行是否始终显示占位图。异步预览返回时，也应确认用户仍选中同一条记录。

[阅读列表复用和绑定示例](https://github.com/mbtwks/boyo/blob/main/docs/listview-patterns.md)

## 3. 让同一套窗口适配深浅主题

图图比较的设置窗口通过主题资源切换外观。标题栏背景和文字颜色分别引用 `?colorFormTitleBack` 与 `?colorFormTitleText`。把这两个值放进主题，可以让多个窗口共享相同的前景色与背景色搭配。

[阅读主题指南](https://github.com/mbtwks/boyo/blob/main/docs/theme.md) · [运行 Boyo 示例](https://github.com/mbtwks/boyo/releases) · [从零创建窗口](https://github.com/mbtwks/boyo/blob/main/docs/getting-started.md)

Boyo 负责界面绘制和交互。图片相似度计算、视频取帧和文件索引由图图比较的业务代码处理。
