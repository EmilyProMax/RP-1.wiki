**[English](CKAN-101)** ｜ **中文** ｜ [中文目录](zh-index)

不知道 CKAN 是什么？别担心，这里有一份非常非常简短的速成教程。

### 目录
* **[CKAN 是做什么的？](#what-does-ckan-do)**
* **[CKAN 是怎么工作的？](#how-does-ckan-work)**
* **[如何配置 CKAN？](#how-do-i-set-ckan-up)**
* **[如何用 CKAN 安装 Mod？](#how-do-i-install-a-mod-from-ckan)**
* **[为什么不应该让 CKAN 安装推荐项/建议项？](#why-shouldnt-i-allow-ckan-to-install-recommendationssuggestions)**
* **[如果复选框位置显示的是 `AD` 怎么办？](#what-if-theres-an-ad-instead-of-a-checkbox)**
* **[我还有更多问题。](#i-have-more-questions)**


### CKAN 是做什么的？
CKAN 是一种简便的方式，用来管理同一个 KSP `GameData` 文件夹里一大堆相互关联的 Mod。它让你能一次快速安装大量 Mod，并确保你拿到的是与你的 KSP 版本相匹配的版本，_而且_确保它们所依赖的其他 Mod 也是正确的版本。

### CKAN 是怎么工作的？
Mod 作者把他们的 Mod 信息告诉 CKAN。CKAN 会前往（例如）他们的 GitHub，为你取得、下载并把 Mod 放到 `GameData` 文件夹中的正确位置。

### 如何配置 CKAN？
下载 CKAN，然后让它指向你的 KSP 文件夹。[如果卡住了，这里有说明](https://github.com/KSP-CKAN/CKAN/wiki/User-guide#adding-game-folders)。

### 如何用 CKAN 安装 Mod？
勾选你想要的一个或多个 Mod 的复选框。然后按下那个大大的绿色「apply changes」按钮。它会说明将要安装哪些 Mod 以及为什么。

### 如果复选框位置显示的是 `AD` 怎么办？
为了防止覆盖你的改动，CKAN 不会覆盖你手动安装或修改过的 Mod 文件夹。如果你添加过或改动过某个 Mod 文件夹，它就会改为显示 `AD`（「Auto Detected」），并阻止你通过 CKAN 修改该 Mod。

### 我还有更多问题。
有一个不错的 CKAN wiki，去读那个吧。
* [CKAN Wiki 首页](https://github.com/KSP-CKAN/CKAN/wiki)
* [疑难排查](https://github.com/KSP-CKAN/CKAN/wiki/Basic-troubleshooting)
* [用户指南](https://github.com/KSP-CKAN/CKAN/wiki/User-guide)
* 安装
  * [在 Windows 上](https://github.com/KSP-CKAN/CKAN/wiki/Installing-CKAN-on-Windows)
  * [在 MacOS 上](https://github.com/KSP-CKAN/CKAN/wiki/Installing-CKAN-on-macOS)
  * [在 Ubuntu 上](https://github.com/KSP-CKAN/CKAN/wiki/Installing-CKAN-on-Ubuntu)
* 以及更多页面。
