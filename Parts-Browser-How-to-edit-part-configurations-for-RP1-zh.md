**[English](Parts-Browser-How-to-edit-part-configurations-for-RP1)** ｜ **中文** ｜ [中文目录](zh-index)

**注意：本页最近经过重写，其准确性尚未经验证。使用风险由你自行承担。**

另见：[部件浏览器 README](https://github.com/KSP-RO/RP-1/blob/master/Source/Tech%20Tree/Parts%20Browser/README.md)

部件浏览器（parts browser）是 RP-1 源码中包含的一个基于浏览器的 JSON 解释工具，便于编辑和生成 RP-1 配置文件。它处理的数值包括科技树位置、成本和入场成本修正。

## 1. 初始设置
部件浏览器最近由 mattwrobel 打包为可执行文件。你可以在 [RP-1/Source/Tech Tree/Parts Browser](https://github.com/KSP-RO/RP-1/tree/master/Source/Tech%20Tree/Parts%20Browser) 文件夹中找到它，文件名为 “app.exe”。要运行它，只需[下载 RP-1 仓库](https://github.com/KSP-RO/RP-1/archive/refs/heads/master.zip)，双击该可执行文件，然后访问 [http://localhost:5000/dashboard](http://localhost:5000/dashboard)。

界面应当是这样的：

![在浏览器中（Chrome）](https://github.com/user-attachments/assets/35a84826-7ede-4aa9-b401-ee7c1678223f)


如果你无法使用 .exe，或者想编辑部件浏览器本身的源代码（不是配置！），可以阅读[本节](#4-备选安装方式)。

## 2. 编辑配置

部件浏览器的完整源代码位于 `RP-1/Source/Tech Tree/Parts Browser` 下的各个 `.py` 文件中。运行时，程序会从 `RP-1/Source/Tech Tree/Parts Browser/data` 中的 JSON 文件加载数据，并在 [http://localhost:5000/dashboard](http://localhost:5000/dashboard) 显示这些数据。加载后你会看到一个主界面——点击右上角的 “Dashboard” 即可查看部件表。

### 2.1. 部件表与编辑器

部件表列出了所有具有 RP-1 配置的部件。在底部你可以翻页并更改每页显示的项目数。*注意，选择较大的每页项目数会让页面慢得爬行。*在表格的标题行中，可以按多种不同类别筛选部件。这样你就能找到想修改的部件，然后用最右列的 “edit” 按钮编辑其配置。此外，如果你要制作全新的配置（例如为新 Mod），可以用顶部的按钮添加新部件。

![添加部件](https://github.com/user-attachments/assets/3eff072d-e707-4aa7-b20a-ff699883e440)


下表列出各个字段及其作用。
|类别|说明|
|---|---|
|Name|用于 MM 打补丁的内部部件名（在配置文件中以 `name = ***` 形式出现）。|
|Title|游戏中显示的部件标题。|
|Mod|部件来源的 Mod。|
|Cost|部件在游戏中的购买成本。|
|Entry Cost|在游戏中解锁该部件的成本。可能受 ECM 影响（见下文）。|
|RO|`RSSROConfig` 字段的值。为 RO 配置的部件应在 RO 配置文件中设置此项。此处应保持与 RO 配置文件中的值一致。如果尚未配置，第一步是先向 RO 提交 PR，然后再制作 RP-1 配置。|
|RP-1|设置 `RP0conf` 字段的值。此项必须勾选，否则部件会被标记为非 RP1，并可能被移到其他类别（由 Filter Extensions）或完全隐藏（由 `NoNonRP0` 文件夹）。|
|Category|从下拉菜单中选出 ```AVIONICS, COMMAND, COMMS, EDL, ELECTRONICS, FLIGHT, HYDROLOX, ION, LS, MATERIALS, NTR, NUCLEAR, ORBITAL, POWER, RCS, SCIENCE, SOLID, SPACEPLANES, STAGED, STATIONS``` 之一。在游戏中无效果，但便于在部件浏览器中筛选部件。|
|Year|部件的现实年份。在游戏中无效果（科技树位置见下文），但便于筛选部件。|
|Orphan|勾选后会把未配置部件的科技树位置设为 Orphan 节点。所有已放置的部件都应保持*不勾选*。|
|Upgrade|用于表示引擎配置升级，而不是实体部件。仅用于引擎配置（mod = `Engine_Config`），不应针对单个部件更改。|
|Entry Cost Mods|见下文的 ECM 小节。|
|Identical Part|见下文的 ECM 小节。|
|Engine Config|定义引擎类型。它在游戏中没有任何功能，因为引擎配置的定义与补丁由 RO 应用，但便于在不同 Mod 中找到同一款引擎。|
|Info|关于该部件的任何补充说明。无实际功能。|
|Technology|科技树位置。必须从下拉菜单中选取，RP-1 才能正确放置。合适的位置可能需要查资料和/或社区讨论。|
|Module Tags|用于 KCT 推出成本倍率。有效选项及其倍率见 `RP-1/GameData/RP-1/KCT_Presets/RP1_KCT_Presets.cfg`。|

### 2.2. ECM（入场成本修正）

RP-1 支持根据已解锁的其他部件来修正部件的入场成本。这样做是为了让来自不同 Mod 的同一部件在任意一个已解锁时，其余的解锁费用降为零，同时也能降低技术相近的部件的成本。例如，解锁 RD-108 后，RD-107 的成本会从约 180,000 降到约 10,000。

编写 ECM 的配置时，第一件事是找到相同部件 ID（Identical Part ID）。它用于识别来自不同 Mod 的同一部件，并把它们视为一体：只要解锁其中一个，所有部件都应用相同的 ECM。接下来你需要为该部件定义 ECM。最简单的方法是找到其他 Mod 中已配置好的相同部件，把数值复制过来。例如，要把一个引擎部件配置为 AJ10-Advanced，搜索所有 Engine Config 为 `AJ10_Adv` 的部件，会得到如下结果：此例中的 Identical Part ID 是 `AJ10 (Adv)`，ECM 是 `AJ10-138`，因此新部件也应使用这些值。

如果没有相似的部件，你就不必操心 Identical Part ID，但可能需要自己编写 ECM。*请注意：[ECM wiki 页面](https://github.com/KSP-RO/RP-1/wiki/Entry-Cost-Modifiers)上的信息已经过时且不正确。*在 RP-1 的开发者出现，把这页改成对当前实现的更详细说明之前（*咳咳*），它基本上是个神秘的黑箱。再说，如果你正在为新部件写配置，那你多半就是 RP-1 的开发者，知道自己在做什么。

## 3. 保存你的更改

完成修改后，页面底部会出现一个列表，显示已更改项目的队列。

![将条目加入队列](https://github.com/user-attachments/assets/7786f42c-e949-4d1e-8836-8c0ac3e6e53a)


要让更改“永久生效”，你需要点击 “Commit Changes to JSON Files”。这会编辑 `RP-1/Source/Tech Tree/Parts Browser/data` 中的 JSON 文件，这样下次从 JSON 文件加载数据时，更改就会保留。最后，你需要点击左上角的 “Generate Configs”。这会编辑 `RP-1/GameData/RP-1/Tree` 中的四个 .cfg 文件（`TREE-Parts.cfg`、`TREE-Engines.cfg`、`ECM-Parts.cfg` 和 `ECM-Engines.cfg`），真正把更改应用到游戏中的正是这些文件。要测试这些更改，你必须把文件复制到 `<your_KSP_install>/GameData/RP-1/Tree` 并覆盖原有内容。等你测试完一切、准备好提交更改以供审核时，fork 一份 RP-1 仓库，然后创建一个拉取请求（pull request）。


# 4. 备选安装方式
如果可执行文件无法运行，你可以尝试安装 Python 3 来运行部件浏览器，可从[此处](https://www.python.org/downloads/)安装。运行安装程序时务必勾选 “Add Python 3.* to PATH”，否则你必须手动把它加入环境变量中的 PATH。然后你需要安装 pip，运行 `Python/Python3*-32/Tools/get-pip.py`。此外你还需要 Flask 和 slugify，因此运行 `pip install flask` 和 `pip install slugify`。之后你需要下载 RP-1 的 master 分支，把整个压缩包解压到一个单独的文件夹，复制名为 `app.py` 的文件的**完整路径**，该文件位于 `RP-1-master/Source/Tech Tree/Parts Browser`。这样的地址示例可能是 `C:\Users\username\Desktop\my folder\RP-1-master\Source\Tech Tree\Parts Browser`（其中 `username` 是你 Windows 用户账户的名字，`my folder` 是你创建的文件夹）。接下来在控制台输入 `cd <path>`（其中 `<path>` 是前面说明的 app.py 文件路径，**不带方括号**），按回车，然后在控制台输入 `app.py` 再按一次回车，等待程序完成处理。恭喜！现在访问 [http://localhost:5000/dashboard](http://localhost:5000/dashboard)。

# 5. Linux



* 基于 Arch 的发行版
  1. 安装 Python：`pacman -S python python-pip`
  2. 下载源代码：`git clone git@github.com:KSP-RO/RP-1.git`
  3. 切换目录到：`cd "RP-1/Source/Tech Tree/Parts Browser"`
  4. [创建 Python 虚拟环境](https://wiki.archlinux.org/title/Python/Virtual_environment)：`python -m venv python_venv`
  5. 切换到该虚拟环境：`source python_venv/bin/activate`
  6. 安装依赖：`pip install slugify flask`
  7. 运行程序：`python app.py`

# 6. 用 `PyInstaller` 打包

为便于使用，可以用 [PyInstaller](https://pyinstaller.org/en/stable/) 把部件浏览器打包成单个可执行文件，无需本地安装 Python。

本流程假定你已安装较新版本的 [Python 3](https://python.org) 并能正常使用。在终端中执行以下操作：

1. 在 `<RP-1 repo>/Source/Tech Tree/Parts Browser` 目录中创建并激活新的[虚拟环境](https://docs.python.org/3/tutorial/venv.html)。在 Windows 上，运行以下命令：`python -m venv ./` 和 `./Scripts/activate`。你可能需要[允许执行 PowerShell 脚本](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)。
2. 安装必要的依赖：`python -m pip install flask slugify pyinstaller`。
3. 生成打包后的可执行文件：`python -m PyInstaller --onefile --add-data "templates;templates" ./app.py`。注意 `PyInstaller` 的大小写。（在 Unix 系统上，分号 `;` 应改为冒号 `:`。）你可能还需要额外参数 `--paths=. --paths=./Lib/site-packages`。
4. 可执行文件会出现在部件浏览器的 `dist` 子目录中。你可以手动把它移出该目录。
