# Widgets

把常用文件夹放在 Windows 桌面上，用卡片看文件，把多张卡片收进抽屉。在其他窗口工作时，也可以按 <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Space</kbd> 呼出快捷轮盘。

**[下载 Windows x64 最新版 · DesktopWidgets.exe](https://github.com/waltertse5175/Widgets/releases/latest/download/DesktopWidgets.exe)**　·　[所有版本](https://github.com/waltertse5175/Widgets/releases)　·　[更新记录](CHANGELOG.md)　·　[反馈问题](https://github.com/waltertse5175/Widgets/issues)

适用于 Windows 10 / 11 x64。中文界面，单个 EXE，下载后即可运行，无需安装 Python。

## 下载后怎么用

1. 点击上方的下载链接。也可以打开[最新发布页](https://github.com/waltertse5175/Widgets/releases/latest)，展开 **Assets**，选择 **DesktopWidgets.exe**。GitHub 自动生成的 `Source code` 压缩包只含仓库文件，里面没有可运行的程序。
2. 把 EXE 放到固定的文件夹，双击打开。首次使用时，阅读提示后点 **我已知晓**。程序会在当前账户的桌面创建「小组件」文件夹。
3. 在管理面板底部的 **新建小组件** 输入一个名称，例如「课程资料」，按 Enter。先把一个测试文件拖到卡片里，双击文件名即可打开。
4. 想整理已有文件夹时，到 **可添加** 点对应的 **+小组件**。以后可以直接在管理面板顶部搜索组件或文件名。

> [!IMPORTANT]
> **整理时会移动原件。** 添加桌面文件夹或把文件拖入卡片时，原件会移入桌面的「小组件」文件夹。移出文件或移除独立组件时，原件会回到桌面。请先备份重要资料。

## 常用操作

<p>
  <img src="docs/images/manager.png" alt="管理面板，顶部搜索，底部新建，中间查看组件和抽屉" width="226">
  &nbsp;
  <img src="docs/images/wheel.png" alt="快捷轮盘，指向课程资料后在内圈显示文件" width="392">
</p>

| 想做什么 | 怎么操作 |
| --- | --- |
| 组件太多，放不下 | 把一张卡片的标题栏拖到另一张标题栏上，合并为抽屉。拖出成员可恢复成独立卡片 |
| 查找文件 | 在管理面板上方输入关键词。搜索匹配组件、抽屉成员和文件夹第一层的名称，不搜索文件正文 |
| 一次查看所有组件 | 点 **展开管理**。左侧放独立组件，右侧放抽屉，向下滚动查看更多 |
| 使用快捷轮盘 | 右键卡片或抽屉，选 **加入轮盘**。按 `Ctrl+Alt+Space` 呼出或收起，点备忘框下方的小齿轮可打开管理界面 |
| 换皮肤或改快捷键 | 点管理面板的齿轮，或左键点任务栏右下角的 Widgets 图标。设置里可换肤、改快捷键、开启自动刷新或开机自启 |
| 临时隐藏、恢复或退出 | 在任务栏右下角找到 Widgets 图标，可能在 **^** 内。右键选 **隐藏小组件**、**显示小组件** 或 **退出小组件**。隐藏时程序仍在运行 |

<details>
<summary>查看更多界面和文件操作</summary>

<p>
  <img src="docs/images/card.png" alt="普通文件卡片" width="198">
  &nbsp;
  <img src="docs/images/drawer.png" alt="抽屉中的五个组件" width="198">
</p>

- 卡片右上角的 **⊞** 按内容自适应大小。文件变动后也可以点 **↻** 手动刷新。
- 在管理列表里点 **移除**，独立组件会立即还原成桌面上的普通文件夹。点抽屉成员的 **移出**，该成员会成为独立卡片。
- **移出轮盘** 只改变轮盘名单。拖动桌面卡片来调整显示位置也不会移动文件。

<img src="docs/images/settings.png" alt="设置面板中的皮肤分组、快捷键和关于入口" width="452">

</details>

## 更新和卸载

- **更新**　进入 **设置 → 关于 → 检查更新**。只有手动检查时才查询 GitHub。发现新版后，点 **前往下载** 打开发布页。先从托盘退出程序，再用下载的 EXE 替换原位置的同名文件，重新打开即可。程序不会自动下载或覆盖旧版。
- **保留数据**　文件和设置都在当前账户的桌面「小组件」文件夹中，配置保存在其中的 `.config`。更新时请保留整个目录。
- **卸载**　如果启用了开机自启，先在设置中关掉。将需要的文件和文件夹移回桌面，退出程序后删除 EXE 和自己创建的快捷方式。删除「小组件」目录前，先检查里面是否还有资料。

## 常见问题

**双击后没有看到新窗口？** 先检查托盘的 **^**，右键 Widgets 选择 **显示小组件**。直接双击 EXE 会保留已运行的实例。需要双击重启时，可以给 EXE 创建快捷方式，在「目标」中的程序路径后加一个空格和 `--restart`。

**为什么轮盘是空的？** 新存档默认不选组件。先新建卡片，再右键选「加入轮盘」。若快捷键被占用，可到设置里改成其他组合。

**下载后显示未知发布者？** 当前 EXE 未做代码签名。请从本仓库的 [Releases](https://github.com/waltertse5175/Widgets/releases) 下载，按对应版本的发布说明核对 SHA-256。来源或校验值不符时请勿运行。

**遇到问题怎么反馈？** 请到 [Issues](https://github.com/waltertse5175/Widgets/issues/new) 提供 Widgets 版本、Windows 版本、分辨率和缩放、操作步骤及实际结果。可在设置中查看日志。公开截图或日志前请遮挡用户名、文件名和个人路径。

## 作者与分享

作者 **[wita](https://github.com/waltertse5175)** · [Telegram 频道](https://t.me/widgets_wita) · [联系邮箱](mailto:waltertse5175@gmail.com)

本工具免费分享，请勿售卖。转载时请注明作者 wita，并附上[项目链接](https://github.com/waltertse5175/Widgets)。
