**[English](Procedural-Avionics)** ｜ **中文** ｜ [中文目录](zh-index)

## 注意：本文已相当过时，且更偏向开发者。请改为参阅 https://github.com/KSP-RO/RP-1/wiki/Procedural-Avionics-Basics 一文。

程序化航电（Procedural Avionics）是 RP-0 的一个扩展，让你可以自行搭建定制的航电单元，而不必依赖预制的航电（可以把它想象成 Procedural Parts，只不过针对的是航电）。事实上，程序化航电正是构建在 Procedural Parts 之上的：我们只是拿来了 RP-0 原有的程序化电池（Procedural Battery），并在其中加入了一个可缩放的航电单元。

### 吨位

在 RP-0 中，航电单元所能控制的质量是有上限的。使用程序化航电部件时，你会注意到它有一个吨位滑块。滑动这个滑块会增加该部件能控制的质量。它能控制的最大质量受两个方面限制：

* 部件效率
* 部件体积
* 配置（后文会详细说明）

效率受科技等级限制，体积受部件的尺寸与形状限制。吨位还可以通过在配置中设定相应的取值来进一步限制。

> 在编辑器的 GUI 中，你会看到一个「利用率百分比（Percent Utilization）」字段，取值范围从 0% - 200%。把航电滑块直接拉满并不总是最好的做法，后文会详细说明。

### 配置

程序化航电可以有不同的配置。例如，助推器航电可能无法开关、耗电量很大，但（相对其可控质量而言）相当轻；而 probeCore 航电在电力方面更高效，但由于其坚固性，会略重一些。上面级可能介于两者之间。

### 最佳利用率百分比

部件利用率上升时，部件成本和部件重量也会随之上升。不过，两者上升的速度并不相同。设想这样一个例子：当你试图在同样的空间里塞进更多的航电控制设备时，你大概应该花些功夫把这些控制设备做得更小、更高效。你越是想把这些部件做得更小、更高效，它们的成本就越高（每可控吨的成本也越高）。然而，由于这些部件更高效，尽管部件总质量仍在上升，你的每可控吨质量实际上反而下降了。因此，我们会得到两条不同的「曲线」：一条质量曲线，一条成本曲线：

* 质量曲线：-(x^2) + 2x（随着利用率上升，每单位可控质量所需的额外质量下降）
* 成本曲线：x^2（随着利用率上升，成本按二次方增长）

> 注意：虽然利用率通常以 0-200% 的范围显示，但上述公式把利用率当作 0-100% 来处理。

由于部件的实际效率取决于其利用率，我们在配置这些部件时就会碰到一个问题。因此，我们把 100% 利用率定义为一个「最佳点（sweet spot）」。如果某个部件的利用率是 100%，那么它的每可控吨成本和每可控吨质量就是配置文件中设定的值。把利用率提高到 200%（并相应地缩小体积，这样你控制的质量仍然不变），你会发现部件质量减少了约 1/3，而成本变成了 4 倍。

> 值得注意的是，这里的质量和成本曲线只定义了部件中航电模块那部分的质量。由于这些部件默认还包含电池，因此还会有取决于部件尺寸的额外质量和成本。

### 电力消耗

电力消耗就没那么复杂了，它随利用率线性变化。在 0% 利用率时（我想不出你为什么会选这个值），耗电量是额定值（最佳点）的 50%。100% 利用率消耗额定值的 100%，200% 利用率消耗 150%。无论部件处于启用还是停用状态，耗电速率都遵循这一规律。

### 科技节点配置

下面来看一个程序化航电的 MM 配置示例。我会在行内注释说明各项内容的含义。


    MODULE
    {
	    name = ModuleProceduralAvionics

	    AVIONICSCONFIG  # A Procedural Avionics unit can have 
	                    # multiple AVIONICSCONFIG nodes
	    {
	        name = booster  # The name of this config

	        TECHLIMIT  # Guidance Unit (Starting), 1m
	                   # We'll define our efficiencies per tech level 
	                   # Sandbox play will pick the best TECHLIMIT per AVIONICSCONFIG
	                   # We generally try to add a comment saying what this confic
	                   # was created from (in this case, the first Guidance Unit)
	        {
	            name = start                # This is the name of the technology that
	                                        # should be unlocked for this to be
	                                        # available.
	                                        
	            unlockCost = 0              # This node is free

	            tonnageToMassRatio = 26.13  # This is how efficient this node is mass 
	                                        # wise at 100% utilization. A higher number 
	                                        # here is more efficient. More than 100%
	                                        # utilization will cause this to be
	                                        # effectively higher too.
	                                        
	            costPerControlledTon = 13   # This is how much the avionics portion of 
	                                        # this part costs at 100% utilization.
	                                        # Lower is better. This goes up exponentially
	                                        # as utilization goes up. 
	                                        
	            enabledProceduralW = 150    # This is the power drain per controllable 
	                                        # ton when this part is active, 
	                                        # again at 100% utilization.
	                                        
	            standardAvionicsDensity = 5 # This helps make procedural avionics
	                                        # match up to their in-game counterparts.
	                                        # It's pretty much part mass / part volume.
	                                        #
	                                        # Another note about this value: generally, 
	                                        # it has no effect on performance efficiency,
	                                        # since this just ties the weight of avionics
	                                        # to the size of the part. In the end, 
	                                        # avionics is still dependant on part mass.

	            minimumTonnage = 15         # No matter what values you have set elsewhere,
	                                        # this is the minimum amout of control you can
	                                        # set this part to.
	                                        # This prevents you from using ultra-small booster
	                                        # units as probe cores.

	            maximumTonnage = 40         # No matter what values you have set elsewhere,
	                                        # this is the maximum amout of control you can
	                                        # set this part to.
	                                        # This prevents you from using unrealistic 
	                                        # sized avioncs units early on.

	            SASServiceLevel = 0         # The service level of the built in SAS Module.
	                                        # All procedural avionics units have SAS modules,
	                                        # this value can range from 0-3
	        }
	        TECHLIMIT # Guidance Unit (Early), 1m
	                  # An example of another, more efficient 
	                  # tech node for the same config
	        {
	            name = earlyAvionics
	            unlockCost = 9000           # This node costs 9000 funds
	            tonnageToMassRatio = 104.16
	            costPerControlledTon = 3.8
	            enabledProceduralW = 6.666
	            standardAvionicsDensity = 2.7504
	            minimumTonnage = 15
	            maximumTonnage = 90         # Notice minimumTonnage stayed the same,
	                                        # while we've increased maximumTonnage
	            SASServiceLevel = 0
	        }
	        TECHLIMIT # Guidance Unit (Early), 2m, 3m average
	        {
	            name = basicAvionics
	            unlockCost = 15000          # This node costs 15000 funds
	                                        # However, if you've purchased the previous node(s),
	                                        # it would only cost 6000 funds

	            tonnageToMassRatio = 940
	            costPerControlledTon = .53
	            enabledProceduralW = 5.81
	            standardAvionicsDensity = 0.083
	            minimumTonnage = 15
	            maximumTonnage = 600
	            SASServiceLevel = 1
	        }
	    }
	    AVIONICSCONFIG # A second config
	    {
	        name = upperStage

	        TECHLIMIT # Able Avionics Package
	        {
	            name = earlyAvionics             # Notice there is no node with the name 
	                                             # of "start".  This will cause the 
	                                             # upperStage config not to be
	                                             # unlocked until later in the gameplay

	            unlockCost = 6000
	            tonnageToMassRatio = 52.8169
	            costPerControlledTon = 4.8
	            enabledProceduralW = 30
	            standardAvionicsDensity = 0.2279
	            minimumTonnage = 3
	            maximumTonnage = 10
	            SASServiceLevel = 0
	        }
	        TECHLIMIT # Agena Avionics Package, with some fudged stats
	        {
	            name = stability
	            unlockCost = 24000
	            tonnageToMassRatio = 108
	            costPerControlledTon = 23
	            enabledProceduralW = 15.625
	            disabledProceduralW = 0.625    # Here we have a new node.  This controls
	                                           # power drain when the part is disabled.
	                                           # this worked the same way as
	                                           # enabledProceduralW
	            standardAvionicsDensity = 0.07
	            minimumTonnage = 3
	            maximumTonnage = 10
	            SASServiceLevel = 3
	        }
	    }
	    AVIONICSCONFIG
	    {
	        name = probeCore

	        TECHLIMIT # Ranger Block I Core
	        {
	            name = basicScience
	            unlockCost = 36000
	            tonnageToMassRatio = 4.327
	            costPerControlledTon = 4425
	            enabledProceduralW = 166.66
	            disabledProceduralW = 2.666
	            standardAvionicsDensity = 0.416
	            SASServiceLevel = 1

	            # Since probeCores should be the least mass efficient, we probably don't
	            # need to add any restrictions on min/max tonnage
	        }
	        TECHLIMIT # Ranger Block III Core
	        {
	            name = miniaturization
	            unlockCost = 45000
	            tonnageToMassRatio = 8
	            costPerControlledTon = 2550
	            enabledProceduralW = 133.33
	            disabledProceduralW = 2.5
	            standardAvionicsDensity = 0.28
	            SASServiceLevel = 1
	            hasScienceContainer = true      # This enables the ModularScienceContainer
	        }
	    }
    }

### 自行编写 TECHLIMIT 节点

我在这里做了一个电子表格，你可以复制它，当作草稿本来帮助配置科技节点。下面我会手动演示一遍我期望别人怎么操作，并且已经在表格顶部为一些早期已有的部件创建了几个节点。

欢迎随时更新这个表格，并提交 PR 来添加新节点。示例 PR 可以在这里找到。

* 新建一行，复制上一行的内容，以获得全部公式。
  * 注意：你应当只需要编辑蓝色列中的数值。
* 查看部件的质量、成本和可控质量，把它们分别填入 D、E、F 列。
* G 列和 H 列应填写航电单元的耗电功率（单位 kW）
* 创建一个与该科技节点中已解锁的现有航电模块尺寸、形状大致相同的部件。
  * 记下它的体积，填入表格的 G 列。（注意：KSP 的 UI 通常以升为单位显示，但表格中使用的是千升。）
  * 把利用率滑块拉到 0，记下它的空重和空载成本，分别填入 H 列和 I 列。
* 此时 L-P 列应当包含 `tonnageToMassRatio`、`costPerControlledTon`、`standardAvionicsDensity`、`enabledProceduralW` 和 `disabledProceduralW` 的数值。
* 设置 `minimumTonnage` 和 `maximumTonnage` 时，我通常把现有航电部件所定义的值分别减半和翻倍。
* 设置 `SASServiceLevel` 时，我直接采用该部件上已有 ModuleSAS 中的数值。
* 设置 `unlockCost` 时，我通常直接取非程序化版本解锁价格的 1.5 倍。

很多时候，一个科技节点下会有不止一个航电单元。这可能是因为它们应当分属两种不同的配置。如果同一配置下有多个航电单元，我建议对它们的数值取平均值。
