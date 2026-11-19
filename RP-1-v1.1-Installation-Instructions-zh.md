**[English](RP-1-v1.1-Installation-Instructions)** ｜ **中文** ｜ [中文目录](zh-index)

> [!WARNING]
> 本安装指南已经过时，不适用于当前版本的 KSP。请改为参阅新版安装指南（https://github.com/KSP-RO/RP-1/wiki/Installation）。

如果你不遵照这些说明操作，你将得到一个无法正常工作的游戏。请把它们通读一遍，正确安装并不困难。

1. 安装一份全新的 KSP 1.3.1
2. [安装 CKAN](https://github.com/KSP-CKAN/CKAN/releases) -> 让它指向你新装的 KSP 1.3.1
3. 让 CKAN 允许使用 1.3.0 作为兼容的 KSP 版本
    * ![设置](https://camo.githubusercontent.com/30fe35af11109d24c53925c2b84e887060cca4dc/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3331393835373232383930353434373433362f3533353633303639323130313635323530342f756e6b6e6f776e2e706e67)  ![1.3 兼容性](https://camo.githubusercontent.com/5b229f6273766b666906c2b82c85a7194e0a8fdb/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3331393835373232383930353434373433362f3533353633303333343839373934363633342f756e6b6e6f776e2e706e67)
4. 通过 CKAN 安装 Realism Overhaul 及其依赖
5. 通过 CKAN 安装 RP-1 及其依赖
6. 通过 CKAN 安装 DMModuleScienceAnimateGeneric
7. 载入 KSP，确认它能正常工作
8. 安装向后移植与补丁（见下文）
9. 载入 KSP，确认它能正常工作
10. 添加部件 Mod、RSSVE，以及你想要的其他任何东西。
11. 开始享受

## 向后移植与补丁

KSP 早已在一段时间前就越过了 1.3.1，因此有些 Mod 我们必须加以修改，才能让 RP-1 的一切保持正常运转。这些向后移植对你的游戏正常运行**是必需的**。

1. **_升级某个 Mod 时，请把旧版本的文件夹从你的 GameData 文件夹中删掉。不要覆盖_**
2. **如果你重新打开 CKAN，要格外小心**，因为它可能会试图覆盖这些向后移植和补丁。**不要让它得逞**
3. 安装更新后的 Contract Configurator -> [Contract Configurator 1.27.2 RP-1 版本](https://github.com/pap1723/ContractConfigurator/releases/download/1.27.2/ContractConfigurator.1.3.1.1.27.2.RP1.zip)
4. 安装更新后的 Real Fuels Backport -> [Real Fuels v.12.7.3](https://github.com/NathanKell/ModularFuelSystem/releases/download/rf-v12.7.3.1-backport/RealFuels_v12.7.3.1.zip)
5. 安装更新后的 CustomBarnKit -> [CustomBarnKit RO-1.1.19.0](https://ksp.sarbian.com/jenkins/job/CustomBarnKit-RO/lastSuccessfulBuild/artifact/CustomBarnKit-RO-1.1.19.0.zip)
6. 安装更新后的 Kerbal Construction Time -> [Kerbal Construction Time - RP-1 版本](https://github.com/KSP-RO/KCT/archive/master.zip)
7. 安装更新后的 X-Science -> [[X] Science Update 5.17-RP1v2](https://github.com/siimav/KSP-X-Science/releases/download/5.17-RP1v2/x.Science.zip)
8. 安装更新后的 B9 Procedural Wings -> [1.3.1 B9 Procedural Wings 向后移植](https://github.com/Rafterman82/B9-Pwings-Fork-Backport/releases/tag/0.1.0)
9. **你照第 1–8 条说明做了吗？如果没做，我们不会提供支持。**
10. 见上文。
12. 看看第 9 条。
12. 不。说真的。读第 9 条。

## 其他选项

这些只是一些你可以额外安装的 Mod。以下是它们的链接：

* Module Manager 向后移植：https://ksp.sarbian.com/jenkins/job/ModuleManager-RO/lastSuccessfulBuild/artifact/ModuleManager-4.0.2.zip
* RSSVE：https://github.com/PhineasFreak/RSSVE/wiki/Installation
* Procedural Fairings for Everything：https://github.com/KSP-RO/ProceduralFairings-ForEverything/releases/tag/v0.2.0
* Kerbal Renamer：https://github.com/KSP-RO/KerbalRenamer/releases/tag/0.8
