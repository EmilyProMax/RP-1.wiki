**[English](How-To-Install-a-Mod-From-Github)** ｜ **中文** ｜ [中文目录](zh-index)

不知道该怎么从 GitHub 安装 Mod？搞不清哪个文件夹该放哪里？别慌，这里有份指南。

从 GitHub 安装 KSP Mod 主要有两种方式，两种我们都会讲：1) 从打包好的 release 安装；2) 下载某个分支并提取其中的 /GameData 内容。之后我们还会讲怎么解压文件夹并放进你的 KSP 实例。

## 下载 release（推荐的安装方式）

### 1. 点击屏幕右侧的这个按钮，进入 releases 页面

![](https://i.imgur.com/49DDZId.png)

### 2. 在 release 页面上（长这样）会有一个或多个压缩包，点它下载。

![](https://i.imgur.com/mmmbYPC.png)

然后[解压并放进你的游戏文件夹](#解压压缩包)。

## 获取某个分支的源代码（较少用的安装方式）

有些 Mod 可能没有 releases 页面，而是要求你直接从源代码下载。

注意：如果某个 Mod 含有 `.cs`、`.csproj` 和/或 `.sln` 文件，而它的源代码里*没有* `.dll` 文件、也没有 releases 页面，那你就需要从源代码构建这个 Mod，而不是直接复制源代码，否则 Mod 不会工作。构建过程比较复杂，请查看该 Mod 的 wiki，或者去问该怎么构建。

### 1. 选择你想要的分支（一般用 master）。

![](https://i.imgur.com/vfA8pz3.png)

### 2. 点击绿色的「Code」按钮，选择 zip 选项。

![](https://i.imgur.com/lWZuwf8.png)

然后[解压并放进你的游戏文件夹](#解压压缩包)。

---

## 解压压缩包

拿到 .zip 之后，你需要把它放进你的 KSP 实例里。

### 1. 解压这个 zip 文件夹

在 Windows 上，右键点击文件夹，选「全部解压缩」。其它平台用 7zip、WinRAR 或你喜欢的解压软件。

![](https://i.imgur.com/9ebSURB.png)
![](https://i.imgur.com/VIZ1Abf.png)

### 2. 在解压出来的文件夹里，找到 GameData 文件夹。

注意不要出现「GameData 里还套一个 GameData」的情况。

![](https://i.imgur.com/svtzw1M.png)

### 3. 把内容复制到你 KSP 的 GameData 文件夹里。

如果你是在更新或替换某个 Mod，通常需要先删掉同名的旧文件夹，再复制过去。

_注意：不一定总是这样。偶尔 Mod 只需要更新已有文件夹里的单个文件（ROTanks 就是这样更新 /GameData/RealFuels/Plugins/RealFuels.dll 的），因此打包文件夹里只会包含那一个文件。这种情况下，删掉旧文件夹反而会把安装搞坏。最佳实践是：替换之前，先确认两个文件夹的内容看起来大致相似。_

![](https://i.imgur.com/gHEE0Ir.png)

_注意：跟 GitHub 上的所有事情一样，拿不准就去查该 Mod 的 wiki 或仓库 readme（希望作者写了！）。readme 会在下载的分支/release 文件夹里，文件名是 /README.md；或者在主页向下滚动时以渲染好的格式显示。_

恭喜，就这些！
