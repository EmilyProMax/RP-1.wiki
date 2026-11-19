**[English](Science)** ｜ **中文** ｜ [中文目录](zh-index)

在 RP-1 中，科学操作与 KSP 原版以及旧版本 RP-0 都不一样。并非所有实验都会带回全部可用科学点：有多个部件依技术水平不同，只返回其中一定百分比的科学点。这种分层系统是一种非常不同的游玩方式，它鼓励玩家向不同的天体和生物群系发送多次任务，以收集全部可用科学点。  

![早期轨道技术的进步](https://cdn.discordapp.com/attachments/329685702247841792/529716190894096394/unknown.png)

实验可以按不同科学学科划分为多个层级。有些实验只有一个层级，单个部件即可提供该实验的全部可用科学点。另一些实验则有多个层级，不同部件只能收集该实验全部科学点中的一定百分比。该百分比在下方列为「**可获得科学**（Science Possible）」。其中可传输的百分比则列为「**传输能力**（Transmission Capability）」。  

例如，实验「**宇宙射线科学**」总共有 3 点科学，分为两个层级。第 1 层级使用部件「_Geiger-Muller Counter_」执行，只能获得 3 点的 37.5%，即 1.125 点科学，这些全部可以传输。第 2 层级使用部件「_Scintillation Counter Cosmic Ray Telescope_」执行，可获得全部 100%，即 3 点科学，这些全部可以传输。  


# 科学实验（SCIENCE EXPERIMENTS）
**本列表已更新至 2019-Mar-16 的 master 分支**  
**请记住：地球上所有地表实验的科学值都约为 0**  

* **生物群系**（Biome）表示该实验可在该情形下的每个生物群系中执行。
* **全球**（Global）表示该实验在该情形下只能执行一次。
* **—** 表示该实验无法在该情形下执行。

[宇航员报告](#宇航员报告astronaut-report) | [生物样本](#生物样本biological-sample) | [宇宙射线](#宇宙射线科学cosmic-ray-science) | [乘员报告](#乘员报告crew-report) | [舱外活动报告](#舱外活动报告eva-report) | [成像光谱测量](#成像光谱测量imaging-spectrometry) | [红外辐射测量](#红外辐射测量infrared-radiometry) | [磁力扫描](#磁力扫描magnetic-scan) | [质谱分析](#质谱分析mass-spectrometry) | [微陨石探测](#微陨石探测micrometeorite-detection) | [轨道摄动](#轨道摄动实验orbital-perturbation-experiment) | [摄影](#摄影photography) | [气压扫描](#气压扫描pressure-scan) | [RPWS](#无线电与等离子体波科学radio-and-plasma-wave-science) | [SCANSat](#scansat) | [空间站科学（早期）](#空间站科学---早期station-science-early) | [表面采样](#表面采样surface-sample) | [遥测分析](#遥测分析telemetry-analysis) | [温度扫描](#温度扫描temperature-scan) | [可见光成像](#可见光成像visible-imaging)  

## 宇航员报告（Astronaut Report）
[Top](#科学实验science-experiments)  
宇航员报告在所有合法的载人**太空舱**上可用（注意：不是飞行器的 _座舱/驾驶舱_），它代表乘员向地面中继的信息。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |       生物群系       |       —      |       —       |    生物群系    |    全球    |

科学总量：10  
层级：1  

**部件信息**  
名称：所有载人太空舱  
科技：Starting Parts  
可获得科学：100%（10）  
传输能力：100%  
  

## 生物样本（Biological Sample）
[Top](#科学实验science-experiments)  
生物样本代表被送入太空供研究的许多不同类型的生物。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      全球     |          —         |       —      |    全球    |   全球   |   全球   |

科学总量：10  
层级：1  

**部件信息**  
名称：Biological Sample Capsule  
科技：Starting Parts  
可获得科学：100%（10）  
传输能力：25%  
  

![](https://cdn.discordapp.com/attachments/329685702247841792/529717827939336202/unknown.png)

## 宇宙射线科学（Cosmic Ray Science）
[Top](#科学实验science-experiments)  
宇宙射线科学基于收集有关辐射的信息。该实验（截至 2019-Mar-16）有两个层级，未来还会扩展以包含更多层级。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |          —         |       —      |    生物群系     |   生物群系    |    全球    |

科学总量：3  
层级：2  

**部件信息 - 第 1 层级**  
名称：Geiger-Muller Counter  
科技：Satellite Era Science  
可获得科学：37.5%（1.125）  
传输能力：100%  

**部件信息 - 第 2 层级**  
名称：Scintillation Counter Cosmic Ray Telescope  
科技：Interplanetary Era Science  
可获得科学：100%（3）  
传输能力：100%  

## 乘员报告（Crew Report）
[Top](#科学实验science-experiments)  
乘员报告在所有载人飞行器上可用，代表乘员向地面中继的信息。未来会向高级太空舱与空间站加入新实验，以扩展这一科学领域。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |       生物群系       |    生物群系    |    生物群系     |   生物群系    |    全球    |

科学总量：3  
层级：1  

**部件信息**  
名称：所有载人太空舱  
科技：Starting Parts  
可获得科学：100%（3）  
传输能力：100%  


## 舱外活动报告（EVA Report）
[Top](#科学实验science-experiments)  
舱外活动报告可由任何乘员完成。它代表在飞行器外部进行的舱外活动。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |       生物群系       |       —      |       —       |    全球   |    全球    |

科学总量：24  
层级：1  

**部件信息**  
名称：所有乘员  
科技：  
可获得科学：100%（24）  
传输能力：100%  


## 成像光谱测量（Imaging Spectrometry）
[Top](#科学实验science-experiments)  
成像光谱测量是一门在紫外、红外等不可见光波段拍摄图像的学科。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|         —        |          —         |       —      |       —       |    生物群系   |    生物群系    |

科学总量：6  
层级：4  

**部件信息 - 第 1 层级**  
名称：Infrared Interferometer Spectrometer (IRIS)  
科技：Interplanetary Era Science  
可获得科学：25%（1.25）  
传输能力：100%  


**部件信息 - 第 2 层级**  
名称：Ultraviolet Spectrometer  
科技：Deep Space Science Experiments  
可获得科学：50%（3）  
传输能力：100%  

**部件信息 - 第 3 层级**  
名称：Near Infrared Mapping Spectrometer (NIMS)  
科技：Exploration Era Science  
可获得科学：75%（4.5）  
传输能力：100%  

**部件信息 - 第 4 层级**  
名称：Advanced Infrared Mapping Spectrometer (AIMS)  
科技：Sample Return Science Experiments  
可获得科学：100%（6）  
传输能力：100%  



## 红外辐射测量（Infrared Radiometry）
[Top](#科学实验science-experiments)  
红外辐射测量用于测量热辐射与温度。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|         —        |          —         |       —      |       —       |    生物群系   |    生物群系    |

科学总量：6  
层级：4  

**部件信息 - 第 1 层级**  
名称：Infrared Radiometer  
科技：Early Human Spaceflight Era Science  
可获得科学：25%（1.25）  
传输能力：100%  

**部件信息 - 第 2 层级**  
名称：High-Resolution Infrared Radiometer  
科技：Interplanetary Era Science  
可获得科学：50%（3）  
传输能力：100%  

**部件信息 - 第 3 层级**  
名称：Two-Channel Infrared Radiometer  
科技：Deep Space Science Experiments  
可获得科学：75%（4.5）  
传输能力：100%  

**部件信息 - 第 4 层级**  
名称：Pressure Modulated Infrared Radiometer (PMIRR)  
科技：Sample Return Science Experiments  
可获得科学：100%（6）  
传输能力：100%  


## 磁力扫描（Magnetic Scan）
[Top](#科学实验science-experiments)  
磁力扫描用于了解行星天体周围存在的磁场。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |         —          |       —      |       —       |   生物群系    |    全球    |

科学总量：5  
层级：3  

**部件信息 - 第 1 层级**  
名称：Early Magnetometer Boom  
科技：Satellite Era Science  
可获得科学：30%（1.5）  
传输能力：100%  

**部件信息 - 第 2 层级**  
名称：Helium Magnetometer Boom  
科技：Interplanetary Era Science  
可获得科学：60%（3）  
传输能力：100%  

**部件信息 - 第 3 层级**  
名称：Fluxgate Magnetometer Boom  
科技：Deep Space Science Experiments  
可获得科学：100%（5）  
传输能力：100%  


## 质谱分析（Mass Spectrometry）
[Top](#科学实验science-experiments)  
质谱分析是一种分析技术，它把化学物种电离，并按离子的质荷比（mass-to-charge ratio）对离子进行分选。这让科学家能够确定其中存在哪些元素。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |          —         |       —      |    生物群系     |   生物群系    |    全球    |

科学总量：6  
层级：4  

**部件信息 - 第 1 层级**  
名称：Ion Mass Spectrometer  
科技：Early Science  
可获得科学：25%（1.5）  
传输能力：100% 

**部件信息 - 第 2 层级**  
名称：Magnetic Ion-Mass Spectrometer  
科技：Interplanetary Era Science  
可获得科学：50%（3.0）  
传输能力：100%  

**部件信息 - 第 3 层级**  
名称：Quadropole Mass Spectrometer  
科技：Lunar Exploration Era Science  
可获得科学：75%（4.5）  
传输能力：100%  

**部件信息 - 第 4 层级**  
名称：Gas-Chromatograph-Mass Spectrometer (GC/MS)  
科技：Deep Space Science Experiments  
可获得科学：100%（6）  
传输能力：100%  

## 微陨石探测（Micrometeorite Detection）
[Top](#科学实验science-experiments)  
微陨石探测用于了解微陨石的速度、成分与出现频率。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      全球*     |          —         |       —      |       —       |    全球   |    全球    |

*只能在真空环境的地表上运行

科学总量：7  
层级：1  

**部件信息**  
名称：Micrometeorite Detector  
科技：Satellite Era Science  
可获得科学：100%（7.0）  
传输能力：100%  

## 轨道摄动实验（Orbital Perturbation Experiment）
[Top](#科学实验science-experiments)  
轨道摄动会影响飞行器、行星乃至恒星的轨道。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|         —        |          —         |       —      |       —       |    生物群系    |    生物群系     |

科学总量：3  
层级：1  

**部件信息**  
名称：Orbital Perturbation Experiment  
科技：Early Human Spacefliht Era Science  
可获得科学：100%（3.0）  
传输能力：100%  

## 摄影（Photography）
[Top](#科学实验science-experiments)  
自航天时代的头几天起，人们就用胶片相机获取地球的图像。该实验基于地球观测卫星。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |          —         |    生物群系    |    生物群系     |   生物群系    |       —      |

科学总量：20  
层级：4  

**部件信息 - 第 1 层级**  
名称：Early Film Camera  
科技：Starting Parts  
可获得科学：25%（5.0）  
传输能力：0%（必须带回，基于探空火箭技术）  

**部件信息 - 第 2 层级**  
名称：Improved Film Camera  
科技：Satellite Era Science  
可获得科学：37.5%（7.5）  
传输能力：12.5%（0.9375）  

**部件信息 - 第 3 层级**  
名称：High Resolution Film Camera  
科技：Surface Science  
可获得科学：75%（15.0）  
传输能力：50%（7.5）  

**部件信息 - 第 4 层级**  
名称：Ultra Resolution Digital Imaging Camera  
科技：Deep Space Science Experiments  
可获得科学：100%（20）  
传输能力：50%（20）  

## 气压扫描（Pressure Scan）
[Top](#科学实验science-experiments)  
气压扫描用于测量空气压力。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |          —         |    生物群系    |     全球    |    全球   |    全球    |

科学总量：3  
层级：1  

**部件信息**  
名称：Barometer  
科技：Starting Parts  
可获得科学：100%（3.0）  
传输能力：100%  

## 无线电与等离子体波科学（Radio and Plasma Wave Science）
[Top](#科学实验science-experiments)  
无线电与等离子体波科学仪器测量由行星磁层与行星际等离子体介质相互作用产生的静电场与电磁场。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      全球*     |          —         |       —      |       —       |    全球   |    全球    |

*只能在真空环境的地表上运行  

科学总量：50  
层级：3  

**部件信息 - 第 1 层级**  
名称：Plasma Wave Detector  
科技：Lunar Exploration Era Science  
可获得科学：37.5%（18.75）  
传输能力：100%  

**部件信息 - 第 2 层级**  
名称：Solar Wind Plasma Analyzer  
科技：Deep Space Science Experiments  
可获得科学：62.5%（31.25）  
传输能力：100%  

**部件信息 - 第 3 层级**  
名称：Radio and Plasma Wave Science (RPWS)  
科技：Sample Return Science Experiments  
可获得科学：100%（50.0）  
传输能力：100%  

## SCANSat
[Top](#科学实验science-experiments)  
下列 SCANsat 实验的科学值有所提高：  

Altimetry LoRes，科学总量：24  
Altimetry HiRes，科学总量：48  
Biome Anomaly，科学总量：48  

## 空间站科学 - 早期（Station Science (Early)）
[Top](#科学实验science-experiments)  
早期空间站有一个实验室，可在其中执行实验。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |       生物群系       |       —      |       —       |    生物群系   |    生物群系    |

科学总量：30  
层级：1  

**部件信息**  
名称：Station Science Module (Early)  
科技：Space Station Prototypes  
可获得科学：100%  
传输能力：100%  

## 表面采样（Surface Sample）
[Top](#科学实验science-experiments)  
表面采样可由任何乘员完成，也可由一个部件完成。它代表在现场分析的样品，或从其他天体带回地球的样品。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |          —         |       —      |       —       |      —      |       —      |

科学总量：24  
层级：1  

**部件信息**  
名称：所有乘员  
科技：   
可获得科学：100%  
传输能力：25%（6.0）  

名称：Soil Mechanics Surface Sampler  
科技：Interplanetary Era Science  
可获得科学：100%（24.0）  
传输能力：25%（6.0）  

## 遥测分析（Telemetry Analysis）
[Top](#科学实验science-experiments)  
遥测分析在所有可被控制的飞行器上可用。它代表与飞行器之间收发的、用于确定位置、健康状态与其他参数的信号。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |       生物群系       |    生物群系    |    生物群系     |   生物群系    |    全球    |

科学总量：2  
层级：1  

**部件信息**  
名称：所有飞行器  
科技：Starting Parts  
可获得科学：100%  
传输能力：100%  

## 温度扫描（Temperature Scan）
[Top](#科学实验science-experiments)  
温度扫描是一个极其简单的实验，返回飞行器所处位置的温度。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系      |       生物群系       |    生物群系    |    生物群系     |   全球   |   全球   |

科学总量：3  
层级：1  

**部件信息**  
名称：Thermometer  
科技：Starting Parts  
传输能力：100%  
可获得科学总量：100%  

## 可见光成像（Visible Imaging）
[Top](#科学实验science-experiments)  
我们拥有的太空标志性图像几乎都是由可见光成像设备拍摄的。这些设备涵盖从月球三号（Luna 3）传回的最早图像，直到从朱诺号（Juno）收到的高质量图像。

| 地表（着陆） | 地表（溅落） | 飞行（低空） | 飞行（高空） | 太空（低） | 太空（高） |
|:----------------:|:------------------:|:------------:|:-------------:|:-----------:|:------------:|
|      生物群系       |          —         |       —      |    生物群系     |   生物群系    |    全球    |

科学总量：12  
层级：5  

**部件信息 - 第 1 层级**  
名称：Early Television Camera  
科技：Satellite Era Science  
可获得科学：10%（1.2）  
传输能力：100%  

**部件信息 - 第 2 层级**  
名称：Basic TV Camera  
科技：Interplanetary Era Science  
可获得科学：25%（3.0）  
传输能力：100%  

**部件信息 - 第 3 层级**  
名称：Improved TV Camera  
科技：Deep Space Science Experiments  
可获得科学：50%（6.0）  
传输能力：100%  

**部件信息 - 第 4 层级**  
名称：Advanced Visible Imaging Device  
科技：Exploration Era Science  
可获得科学：75%（9.0）  
传输能力：100%  

**部件信息 - 第 5 层级**  
名称：High Resolution Imaging Device  
科技：Advanced Science Experiments    
可获得科学：100%（12.0）  
传输能力：100%  
