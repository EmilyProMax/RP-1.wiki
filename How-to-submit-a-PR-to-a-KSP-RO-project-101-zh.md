**[English](How-to-submit-a-PR-to-a-KSP-RO-project-101)** ｜ **中文** ｜ [中文目录](zh-index)

本指南假定你对 GitHub 没有任何先前了解，但假定你知道自己想为项目贡献哪些改动。

## 基础

首先，如果你还没有账号，需要先[创建一个 GitHub 账号](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home)。

要想向某个项目提交改动，你需要打开你想贡献的那个项目的 GitHub 页面，然后点击右上角的 `fork`（派生副本）。这会创建一个 ***项目的独立副本***，你可以在其中随意修改，而不会影响原项目的任何内容。本教程后续使用的都是这个版本的项目，而不是主项目。请注意，每个项目只需做一次；下次你想向同一个项目贡献内容时，继续使用你刚创建的这个 fork 即可。

<img src="https://user-images.githubusercontent.com/62522391/175009508-5d83993f-1fb1-48bf-b678-886061720b5f.png" width=800/>


## 添加你的改动
有了项目的新副本后，你需要把自己的改动加进去。这可以通过几种方式完成，本页会介绍其中一部分。如果你不确定如何为测试目的编译代码，可以参照[这份指南](https://gist.github.com/HB-Stratos/f95fd86264013f82c66e6cd344452dbf)。（注意不要把你为了编译而对 .csproj 文件所做的任何改动 commit（提交）上去）

[Web-VSCode](https://github.com/KSP-RO/RP-0/wiki/How-to%3A-submit-a-PR-to-a-KSP-RO-project-101/#visual-studio-code-for-the-web)

[VSCode](https://github.com/KSP-RO/RP-0/wiki/How-to%3A-submit-a-PR-to-a-KSP-RO-project-101/#using-visual-studio-code-on-your-own-pc)

## 网页版 Visual Studio Code
做简单改动最方便的方式之一，是使用网页版的 Visual Studio Code（VSCode）。在浏览器中打开你 fork 的项目，然后按 `.` 即可进入 Web-VSCode。（桌面版 Visual Studio Code 对较大的改动也非常有用，见[下文](https://github.com/KSP-RO/RP-0/wiki/How-to%3A-submit-a-PR-to-a-KSP-RO-project-101/#using-visual-studio-code-on-your-own-pc)）

把改动做在新 branch（分支）上而不是做在 `master` 上，更便于跟踪你的改动。在 web-VSCode 中，点击窗口左下角当前分支的名称，然后在弹出的对话框中点击 `Create New Branch...`，即可新建分支。新分支的名称其实并不重要，但如果名称能反映所做改动，跟踪不同分支会更方便；实在想不出更好的名字，就叫 `patch-1` 也行。

![图片](https://user-images.githubusercontent.com/62522391/172427308-b3c48f63-043a-4a90-8929-845cee90e796.png)

在 web-VSCode 中建好新分支后，你需要对文件做出改动。

在 web-VSCode 中完成修改后，还需要把这些改动真正加入项目。这要在 VSCode 的 `Source Control` 标签页中完成。

![图片](https://user-images.githubusercontent.com/62522391/172428182-f4464cbb-7ab1-4908-8983-c1a4b70c9951.png)

这里，你的所有改动都列在「Changes」标题下。点击其中某个文件会打开一个分栏窗口，你可以在其中对比改动前后的文件。把鼠标悬停在列表中的某个文件上会显示 3 个图标：「Open File」、「Discard Changes」和「Stage Changes」。点击「Stage Changes」会把该改动从「Changes」标题移到新的「Staged Changes」标题下。只有被移到这个「staged」区域的改动，才会在你 commit 时被纳入实际项目。

暂存改动后，填写一条简短的 commit 信息说明你的改动做了什么，然后点击「Commit and Push」。这会把改动加入你个人的项目 fork。

![图片](https://user-images.githubusercontent.com/62522391/172429089-0e1b664c-79a5-4346-a2ce-eaee508d4be6.png)

现在你需要创建一个 Pull Request（拉取请求），以请求把你的改动 merge（合并）进原仓库。本页在介绍完其他添加改动的方式之后，会在[下文](https://github.com/KSP-RO/RP-0/wiki/How-to%3A-submit-a-PR-to-a-KSP-RO-project-101/#making-a-pull-request)介绍这部分内容。

## 在自己的电脑上使用 Visual Studio Code
本节依赖上文[网页版 VSCode](https://github.com/KSP-RO/RP-0/wiki/How-to:-submit-a-PR-to-a-KSP-RO-project-101#visual-studio-code-for-the-web)一节中的内容。如果你还不熟悉 web-VSCode，请把那一节也读一遍。
### 安装 VSCode
要在本地电脑上使用 VSCode，你需要先下载它，可以从[官网](https://code.visualstudio.com/)或 [Microsoft Store](https://apps.microsoft.com/store/detail/visual-studio-code/XP9KHM4BK9FZ7Q)下载。

### 配置 Git 以便与 VSCode 配合使用
`I am not sure if this section is needed. If it is, please edit this section with your experience!`

### 把仓库克隆到你的电脑
安装 VSCode 后，需要在你自己的电脑上取得一个与你的 fork 仓库关联的副本。做法是在没有打开任何文件夹或项目的情况下启动 VSCode，然后进入 `Source Control` 标签页。如果你在 VSCode 中打开了某个文件夹，而源代码管理标签页看起来不像下面左图那样，你可以改为通过菜单栏使用 `File > New Window`（第 3 项）打开一个新窗口。

在 `Source Control` 标签页中，选择 `Clone Repository` 选项，然后在弹出的提示框中粘贴仓库 fork 的链接。该链接可在你的 fork 的 GitHub 页面上、绿色的 `Code` 框内找到：点击所显示链接旁的复制图标，或像复制其他任何文本一样直接复制该链接。

在提示框中提交 fork 的链接后，VSCode 会询问把文件放在哪个位置。请注意，你选择的位置是主文件夹所要放入的*上层*目录，而不是所有内容直接放置的位置。（将创建的结构是 `Some/Where/On/Your/PC/SelectedFolder/projectFolder`）

<img src="https://user-images.githubusercontent.com/62522391/210783819-762a352e-77e7-4209-a04f-c02f97af581a.png" width=500/>
<img src="https://user-images.githubusercontent.com/62522391/210785911-0c2feb7b-e049-4924-a167-7196b35d14ca.png" width=500/>

完成这些后，你就可以对文件做出改动了。请记住，在改动过程中，你可以在 VSCode 的 `Version Control` 标签页下查看已经做出了哪些改动。

做出改动后，把改动真正加入你的 fork 的流程与使用 Web-VSCode 时相同（见上文）。唯一的额外步骤是：执行「commit」（提交）时，改动不会自动推送到 GitHub。这需要改为手动操作：在空的 `source control` 标签页中点击 `Sync Changes`（如下所示）。如果由于存在其他未包含在该次 commit 中的改动，导致这个标签页不为空，那么点击 VSCode 窗口左下角分支名旁的按钮同样可以做到这一点，把改动推送到 GitHub。

![图片](https://user-images.githubusercontent.com/62522391/210789561-ba0c87f1-81ec-478d-9ce9-8d54a23c1dfc.png)

现在你需要创建一个 Pull Request，以请求把你的改动合并进原仓库。

## 创建 Pull Request

在 GitHub 上打开该仓库的 fork。GitHub 应该已经检测到新的改动，并显示一个框询问你是否要创建 Pull Request。如果这个框没有出现，那么在查看你的新分支时使用 `Contribute` 按钮（图中用红线标出）也能起到同样的作用。

![图片](https://user-images.githubusercontent.com/62522391/172429542-038fd418-4744-4a90-898b-fe744b82ce75.png)

点击「Compare & pull request」按钮。在这里你可以修改 PR 的标题或添加评论。如果你想贡献到 `master` 以外的分支，需要修改「base:」字段。向下滚动，你就能看到这个 PR 中将包含的所有改动。请确认它们确实是你预期的内容！
