**[English](How-to-Install-a-Pull-Request)** ｜ **中文** ｜ [中文目录](zh-index)

那么，你想下载并安装你最中意的 PR（Pull Request，拉取请求），因为它带来了一些你想试用的顺手新功能，但你又懒得等到 Mod 正式发布后才按原定方式去体验。事先警告：并非所有 Pull Request 质量都好，有些甚至可能直接把你的游戏弄坏。（这我有经验）

我们需要考虑两种类型的 Pull Request。

---

## 无需编译！

对于第一种类型，我们来看 RP-1 的 [Early Lunar Habitation 项目](https://github.com/KSP-RO/RP-1/pull/2582) PR，它已在 [v4.4.0.0](https://github.com/KSP-RO/RP-1/releases/tag/v4.4.0.0) 中合并。
打开「Files Changed」标签页，看看这个 PR 改动了什么。

<img width="850" height="191" alt="image" src="https://github.com/user-attachments/assets/867f1e49-f15e-4cd8-af4e-7cb082c11abe" />

现在看看屏幕左侧，了解这些改动发生在哪些文件夹里。

<img width="957" height="1184" alt="image" src="https://github.com/user-attachments/assets/fbc73a88-ed87-4693-a61d-7a5e6d7ce749" />

如果*所有*改动都包含在 `GameData` 内（或者，对 RP-1 来说，在 `Source/Tech Tree` 内）*，那么恭喜你，你得到一个**仅改动 GameData 的 PR**。对这类 PR，你只需要获取该 PR 所拉取的那个仓库/分支（branch）中改动过的文件。点击下图中箭头所指的文本，即可找到这个仓库。

###### *更具体地说，若改动中不包含对以 `.dll`、`.cs`、`.csproj` 和/或 `.sln` 结尾的文件的改动。（假设全部代码都是 C#）

<img width="1056" height="196" alt="image" src="https://github.com/user-attachments/assets/b6fee43d-36ee-4d5d-a3bb-a912c7560bba" />

现在，你可以按照[从源代码下载 Mod](https://github.com/KSP-RO/RP-1/wiki/How-To-Install-a-Mod-From-Github#grabbing-a-branchs-source-code-the-less-common-way-to-install)的标准流程操作，注意不要删掉原有安装中存在的任何 `.dll` 文件。如果你要下载多个 PR，而它们改动了同一个文件，请尽量以破坏性最小的方式把它们合并起来，并留意这些改动最初是如何组织的。对 RP-1 来说，你可以忽略对 Source/Tech Tree 的任何改动，因为它们不会影响你的游戏体验。

> [!WARNING]
> 每当你下载某个分支的整个仓库 zip 并把它解压到游戏文件夹时，你都在做这些可能危险的操作，它们可能让你的安装处于损坏状态：
> - 该分支可能基于官方仓库的某个状态，其改动相对某个正式发布版本可能超前，也可能落后。用分支解压并替换文件，实际上可能意外地升级/降级你的 RP-1 版本，或至少让它偏离某个带编号的正式发布版本。
> - 这会破坏 CKAN 对你游戏数据如何更新的假设。CKAN 会尽量与用户手动安装的数据和平共处，但我认为它处理不了 CKAN 所安装 Mod 文件内部的变化。下次 CKAN 更新你改动过的 Mod 时，它可能仍会留下你在更新前手动添加的那些额外文件。更新后，这些文件不保证能与新的核心 Mod 行为兼容。
> - 如果该 PR 删除了某些文件，把压缩包解压到游戏文件夹并不会执行这些删除。
> 
> 更可靠的升级方法是：有条理地逐个查看 PR 中改动过的文件，并重新应用这些改动。如果唯一的改动只是新增了几个文件，这就相当容易。如果你对 git 非常熟悉，可以自己克隆/fork（复刻）一份 RP-1，并用 git 工具把 PR 合并（merge）到你自己的副本里。你仍然需要管理与官方仓库的同步；在获取该 Mod 最新的官方发布版本之后，你可能还得重做合并。
> 另外要记住，RP-1 的 PR 也常常依赖 RO、ROKerbalism 等 Mod 的其他 PR。这些依赖通常会在 PR 的描述/评论里给出链接。你需要对这些 Mod 也做同样的处理。

---

## 需要编译

对于第二种类型，我们来看 RP-1 的[这个 PR](https://github.com/KSP-RO/RP-1/pull/2569)。如果打开「Files Changed」标签页，你会注意到有些被改动的文件*并不*在 `GameData` 或 `Source/Tech Tree` 中。

<img width="922" height="656" alt="image" src="https://github.com/user-attachments/assets/c7c50ac8-c679-496c-9c91-b44c5b370c73" />

这意味着，如果源代码中不包含更新后的 `.dll` 文件，那么单纯复制仓库的源代码是不行的。（对 PR 来说，通常都不会包含。）

从这里开始你有三个选择。

如果你在该 PR 的仓库中看到发布（release）页面，那么他们很可能已经替你构建好了 `.dll`。多好啊！

<img width="327" height="168" alt="image" src="https://github.com/user-attachments/assets/b3f567b9-42da-4956-8459-1fecb777853e" />

打开该发布页面，按照其中的说明操作，并通过那里下载这个 Mod。

如果没有，就回到该 PR 的「Conversation」标签页。

<img width="955" height="200" alt="image" src="https://github.com/user-attachments/assets/c1a196e9-a9c9-45dc-9d4a-77c2ab328c14" />

如果你看到某条消息里包含一个 `.zip` 文件，那太好了！那也完全可以用，正常下载它即可。

<img width="1169" height="236" alt="image" src="https://github.com/user-attachments/assets/43d39f23-03b1-46d4-9052-5ca80377917e" />

如果还是没有，那到这一步你基本就没有别的办法了。你可以试着自己编译源代码来生成 `.dll` 文件，或者（客气地）请 PR 作者替你生成。
