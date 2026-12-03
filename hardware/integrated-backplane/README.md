# MCI 845 Cluster Integrated Backplane

[主工程](integrated-backplane.eprj3) · [复位与供电排针](#management-header) · [顶面供电布局](#top-side-power-placement)

## Electrical Design

在桌面客户端打开 [MCI 845 Cluster](integrated-backplane.eprj3)。槽位编号与角色见 [System Architecture](../../docs/architecture.md)，各槽母座的针脚和差分线序见 [Core Board Connector](#pin-mapping)。

主工程采用以下三张原理图。

| Sheet | Contents |
| --- | --- |
| [Coreboard](sch/Backplane/Coreboard.esch2) | 六个核心板母座及触点定义，J11 双排 24 针管理接口（六路 UART、复位和供电） |
| [Power](sch/Backplane/Power.esch2) | 12 V 输入保护、电子保险、槽位与风扇支路、交换芯片稳压和去耦 |
| [Ethernet](sch/Backplane/Ethernet.esch2) | 交换芯片、时钟、复位、启动配置和 RJ45 上联 |

六块核心板按两列三行排列，从背板上方垂直插入。核心板侧是 22 触点公头，背板侧是顶插母座。左列从上到下为 Slot 0、1、2，右列为 Slot 3、4、5。7020 风扇在左侧，外部接口集中在右侧。

## Slot Placement

六个 TE 1735284-5 母座从 PCB 顶面看均旋转 180°，7 触点段在右，15 触点段在左，散热片朝 −Y。母座与无焊盘、不计入 BOM 的 MECH1–MECH6 分开放置。机械模型取自 [845 核心板库](#mci-845-core-board)。[母座资料](https://www.te.com/en/product-1735284-5.html)

坐标沿用 EDA 工程原点，单位为 mm。左板边 X = −7，下板边 Y = 0。表中为母座封装原点；核心板 STEP 插合端面中心相对各母座原点偏移 (−0.235, +2.300)，按模型的两组触点中心线对齐。插合端面暂放在背板顶面上方 6.20 mm，距母座外壳顶部约 3.64 mm。最终插合深度用实板和母座配对核实。

| Row | Left slot | X | Y | Right slot | X | Y |
| --- | --- | ---: | ---: | --- | ---: | ---: |
| Upper | Slot 0 / J1 | 25.75 | 55.75 | Slot 3 / J4 | 77.75 | 55.75 |
| Middle | Slot 1 / J2 | 25.75 | 35.75 | Slot 4 / J5 | 77.75 | 35.75 |
| Lower | Slot 2 / J3 | 25.75 | 15.75 | Slot 5 / J6 | 77.75 | 15.75 |

实物极限叠放间距约 18 mm，试装版将同列母座中心距设为 20 mm。两端母座中心分别距板边 15.75 mm、9.25 mm。散热片朝 −Y，按插合端偏移计算，已插卡组的 Y 包络为 1.05 至 61.30 mm；鳍尖距下板边约 1.05 mm，另一侧扣脚距上板边约 3.70 mm。按竖插 STEP 实体测距，四组同列相邻卡在完全插合时的最小净空均为 0.98 mm，位于散热片鳍尖与邻板背面的 IC 封装之间。沿插拔轴投影各实体的三角网格，板面保持平行时，投影轮廓最窄间距也约为 0.98 mm。弹簧扣尖与鳍片在板面上错开。六块核心板的整体横向包络为 X = 0.865–102.165 mm，中心 X = 51.515 mm，与 MH1、MH2、MH5、MH6 四个孔心的平均 X 坐标相差 0.003 mm。两列中心距为 52 mm，同排相邻卡的最小实体净空为 4.00 mm，发生在 FR4 侧边。首件用两块实板和实际母座复测鳍尖净空，并检查轻微倾斜插拔时的擦碰。

## Board Outline and Mounting

主工程 PCB 外形为 **140 × 65 mm**，R3 圆角。板框 X = −7–133、Y = 0–65 mm。板上有六个安装孔。

## Management Board and Models

J11 的针位、复位接法和装配条件见 [Management Header](#management-header)。

## Panel and Ethernet

右侧面板提供千兆 RJ45 上联和圆筒式 12 V DC 输入。六槽串口从板内 J11 引出。

RTL8370N-VB-CG 的 P2、P1、P0、P5、P6、P7 依次连接 SLOT 0–5，每槽四对 MDI 差分线。P4 接内置网络变压器的 HR911130A 上联口，P3 预留。首件逐槽验证千兆协商和双向传输。

J9 的绿灯和黄灯分别通过 R43、R44（各 470 Ω）接 3.3 V，由 U5 的 P4LED2（79 脚）、P4LED1（81 脚） 灌电流驱动。80 脚 EEPROM_MOD 保持悬空。PHY 侧公共中心抽头 P1 经 C61（100 nF）接地。P10 和两个金属屏蔽脚直接连接背板 GND。首件记录断链、百兆、千兆和持续传输时两灯的实际表现。[瑞昱数据手册](https://atta.szlcsc.com/upload/public/pdf/source/20250217/468C3E67021922D5BAC9984AC959B20B.pdf) · [HanRun HR911130A 接线图](https://hrdzen.oss-cn-beijing.aliyuncs.com/202601/1ba07be89265140.pdf) · [PINE64 Clusterboard 原理图，第 2 页](https://files.pine64.org/doc/clusterboard/PINE64%20CLUSTER%20BOARD_2_2_Schematic.pdf#page=2)

HR911130A 图纸第 3 页给出 PCB 孔位和面板开孔，未标注板上禁铜多边形。插座集成磁性器件，保持现有 PHY 信号、中心抽头和屏蔽脚的连接定义。Zero 安装高度需要覆盖 RJ45 外壳、排针插头及线缆转弯空间；风扇两针端子需要按配套插壳和线束复核拔插行程。

U9（LTC2909ITS8-3.3）监测 L4、L5 后的 3.3 V 和 1.1 V 模拟电源，两路均越过门限后至少再等 150 ms 释放复位。两路标称门限分别为 3.21 V 和 1.065 V。U3、U4 的反馈分压采用 0.1% 电阻，标称输出分别为 3.361 V 和 1.118 V。首件在磁珠后测满载最低电压、纹波和复位释放时刻。L4、L5 采用 BLM21PG121SN1D。Y1 采用 25 MHz、18 pF 负载的 ABM3-25.000MHZ-D2Y-T，C25、C26 各 27 pF，板上寄生电容计入实际负载。[LTC2909 数据手册](https://www.analog.com/media/en/technical-documentation/data-sheets/2909fb.pdf) · [Abracon ABM3 数据手册](https://abracon.com/Resonators/abm3.pdf)

## UART Console

六个槽位的 UART 直接引到 J11，使用外接多路 TTL UART 模块。针位、信号方向和供电接法见 [Management Header](#management-header)。

## DC Power

背板统一焊装 99 个元件。5 V 支路的 U2、L1、R5、R6、C7–C12 固定空焊。J11 第 9 脚留空，Zero 单独供电。六槽、风扇和交换芯片由电子保险后的 BUS_12V 供电，U3、U4 分别生成 3.3 V 和 1.1 V。

使用外置稳压 12 V / 10 A 适配器。按原供电预算，六块核心板合计 7.2 A，背板和风扇暂估 0.8 A。首件需实测六槽冷启动与满载电流。

[Power](sch/Backplane/Power.esch2) 使用 TVS 和并联 P 沟道 MOSFET 处理输入保护，由 TPS259824O 控制上电斜率和过电流关断。U1 输出的 BUS_12V 同时为六个槽位和两针风扇端子 J8 供电。J8 采用 JST B2B-XH-A 白色直插件，位于顶面左板边，针列沿 Y 轴，中心为 (−3.25, 25.25) mm。线端使用 XHP-2 插壳，从上方插入。靠上板边的 1 脚为 BUS_12V，2 脚为 GND。风扇直接插接时全速运行；需要手动调速时，可在 J8 与风扇之间串接适配两线无刷风扇的旋钮调压模块，最低档按所选风扇的冷启动电压设定。三路 TPS54302 的输入并接 BUS_12V，其中 5 V 支路固定空焊。元件初值按 10 A 输入设计目标选取，整板过流门限、输入斜率、稳压环路和温升按实测定型。 [TPS25982 数据手册](https://www.ti.com/lit/ds/symlink/tps25982.pdf) · [TPS54302 数据手册](https://www.ti.com/lit/ds/symlink/tps54302.pdf)

首版采用圆筒式 12 V DC 电源入口（J7）。按 10 A 设计目标校核插座、配套插头和线束在机内温度下的载流能力。圆筒方案以额定 11 A 的 Switchcraft RAPC10 插座及 S10K 插头为参考。实际封装和面板开孔按所选电源插头及其配套插座确定。 [插座规格](https://www.switchcraft.com/high-amperage-power-jack-silver-terminal-plating-through-hole-termination/rapc10/) · [配套图纸](https://www.switchcraft.com/assets/1/24/S10_SERIES_CD.PDF?6397=)

12 V 主干沿用 8.93 A 连续负载作为铜损设计预算，Zero 由独立电源供电，单槽按 1.2 A 核算。以 20 °C 铜电阻率 0.0172 Ω·mm²/m 估算，给供电方向的主干和每槽支路各分配 50 mV 铜损预算，对应电阻上限分别为 5.60 mΩ 和 41.7 mΩ。地回路、端子接触电阻和温升另计。DC 正极接 VIN_12V_RAW。输入 TVS 故障时由外部电源的短路保护切断或限制电流。U1 监测总电流；支路导线和触点的故障承受能力需结合电源关断时间核对。主干首选线宽为 3.2 mm，槽位支路以 0.8 mm 为初始设计目标，载流能力按并联铜面、焊盘入口和实际换层过孔共同核算。[IPC-2152](https://www.ipc.org/TOC/IPC-2152.pdf)

六个核心板槽位各有 4 个 12 V 焊盘和 7 个地焊盘，每个 12 V 焊盘沿中心线直出至独立过孔，每槽四孔共线，孔距 1.27 mm，钻孔直径 0.30 mm。六槽的电源和地过孔均从焊盘同一侧引出，孔心距焊盘端边 0.41 mm。J2 的 16 脚地孔沿孔列横移 0.70 mm，避开背面交换芯片焊盘。J2 的四个电源过孔在 L2 以 0.85 mm 宽的铜线相连。J2 下方的 12 V 铜面由局部跨接连通，其中一段顶层支路线宽为 0.42 mm，满载验证时应计入该段及其换层过孔的压降。

输入保护集中在 DC 口旁。降压器件布局和电容用途见 [Top-Side Power Placement](#top-side-power-placement)。按持续 8 A 估算，主供电路径每增加 10 mΩ 串联电阻就会产生 0.64 W 损耗和 80 mV 压降。样机装到底座后，在六槽同时满载时测量插头触点、Q1/Q2 和 U1 的压降与温升，同时记录顶面降压区、底面交换芯片及靠出风端核心板的温度。

## Fabrication

四层采用嘉立创 **JLC041621-7628**，标称板厚 1.6 mm。外铜 70 µm，两内层各 30 µm，上下 7628 半固化片各 0.203 mm（Dk 4.4），芯板介质 1.03 mm（Dk 4.6）。L2 承载 BUS_12V 配电和部分信号，L3 铺 GND，为底层信号提供紧邻的参考面。顶层和底层均铺 GND，底层的局部电源铜区优先填充。外层差分以距连续参考面 0.203 mm、线宽 0.22 mm、边到边间距 0.22 mm 为起点。二维准静态奇模估算约 100 Ω，模型包含阻焊和梯形蚀刻，投产线宽以该叠层的板厂阻抗复核为准。内层和参考面有缺口的走线需要单独处理。[嘉立创叠层](https://jlcpcb.com/impedance) · [阻抗计算器](https://jlcpcb.com/pcb-impedance-calculator/)

U5 位于底层，中心坐标为 X=32.50 mm、Y=24.50 mm。六个插槽的定位孔与 U5 本体外包络至少相距 0.86 mm，与 U5 焊盘至少相距 0.79 mm。C56–C60 在 U5 下侧排列。底层走线优先用于以太网。当前 S0 至 S5、RJ45 分别接通 1、0、2、3、3、4、1 对，合计 14/28 对。整板仍有 294 条飞线。差分对内长度容差为 0.254 mm。J11 两列针之间留出走线禁区。三颗降压电感的 SW 焊盘下方各设一块 L2 走线禁布区。

打样前按所选叠层复核差分阻抗、换层回流和 12 V 载流能力。生产文件从同一修订的嘉立创 EDA 工程导出，包括 Gerber、贴片坐标和 BOM。按[供电装配定义](#dc-power)核对固定空焊位后，将生产文件附到对应的 GitHub Release。阻焊选绿色。

## Management Header

J11 是 2×12、2.54 mm 双排直插公针，型号为 Samtec TSW-112-07-G-D，提供六槽 UART、六槽复位、交换机复位、3.3 V 和公共地。使用杜邦线按信号名连接 Zero。方形焊盘为 1 脚。

| Odd pin | Signal | Even pin | Signal |
| --- | --- | --- | --- |
| 1 | S0_RESET | 2 | S1_RESET |
| 3 | S2_RESET | 4 | S3_RESET |
| 5 | S4_RESET | 6 | S5_RESET |
| 7 | SW_RESET_N | 8 | GND |
| 9 | SYS_5V（空焊，留空） | 10 | SW_3V3 |
| 11 | S0_UART_TX | 12 | S0_UART_RX |
| 13 | S1_UART_TX | 14 | S1_UART_RX |
| 15 | S2_UART_TX | 16 | S2_UART_RX |
| 17 | S3_UART_TX | 18 | S3_UART_RX |
| 19 | S4_UART_TX | 20 | S4_UART_RX |
| 21 | S5_UART_TX | 22 | S5_UART_RX |
| 23 | GND | 24 | GND |

J11 的 1–6 脚分别直连 SLOT 0–5 的 R05（母座焊盘 3），每路可单独短接到 8 脚 GND 触发复位。使用 Zero 控制时，将 GPIO 配为开漏，拉低触发、切回高阻释放，关闭 GPIO 内部上拉。[核心板针脚与实测电平](#short-group)

7 脚与 U9 的开漏复位输出共线。外部控制器通过开漏输出拉低复位，释放时保持高阻。9 脚留空。Zero 使用独立电源，通过杜邦线连接所需信号和公共地。10 脚提供 3.3 V 辅助输出。

11–22 脚按核心板方向标注。外接八路 TTL UART 模块使用其中六路，各槽 TX 接模块 RX，各槽 RX 接模块 TX，模块地接 23 或 24 脚。模块逻辑电平按核心板金手指实测值选择。风扇使用独立两针 J8。

PCB 顶面的 J11 中心为 (106.325, 22.39) mm，长边沿 Y 轴。靠板下边的 1、2 脚中心位于 Y = 8.42 mm，与 Zero 排针下端对齐；1 脚为方形焊盘。24 针均已与原理图网表核对，两列之间留有走线禁区。试装时核对插满核心板后的插头高度、出线方向和插拔净空。

## Top-Side Power Placement

从顶面看，RJ45 下方第一排从左到右是 C24、C23、C1，中心 Y = 32.92 mm，中心距 7.5 mm。第二排是 L3、L2、L1，中心 Y = 25.12 mm，中心距 7.5 mm。三颗电容的负极条均朝 +Y，对应 2 脚 GND。三颗电感的 1 脚均朝 −Y，对应各自的开关节点。两排共用三条列中心线，X 坐标依次为 113.43、120.93、128.43 mm。两排大件到上方 RJ45 和下方 J7 的净距均约 4.12 mm。三颗降压芯片及其反馈、去耦和自举器件位于背面。Zero 下方大件和杜邦插头的装配净空按实际铜柱高度核对。

背面 U4 的开关节点 U4_SW 接顶面电感 L3。C22 连接 BOOT 与 SW，输入旁路和反馈网络均已布线。

### Unpopulated 5 V Supply

5 V 支路的 U2、L1、R5、R6、C7–C12 固定空焊，J11 第 9 脚留空。U3 和 U4 的 VIN 及各自输入电容直接连接电子保险后的 BUS_12V。

按 12 V 输入、3.361 V 和 1.118 V 输出，理想连续导通模式下，400 kHz 时两路所需导通时间分别约为 700 ns 和 233 ns；按 510 kHz 核算分别约为 549 ns 和 183 ns。TI 给出的最小导通时间为 110 ns 典型值。保留 L2 = 6.8 µH 和 L3 = 2.2 µH，在 290 kHz、标称电感量下，估算电感峰峰纹波分别为 1.23 A 和 1.59 A。按负载电流加半个纹波核验峰值电流，并计入输入电压和电感容差。首件需测量 12 V 偏压下输入旁路效果、六槽启动与端口满载时的磁珠后电压、复位和 U3/U4 温升。[TI TPS54302 数据手册](https://www.ti.com/lit/ds/symlink/tps54302.pdf)

### Capacitor Functions

| Reference | Value / Rating | Rail | Function |
| --- | --- | --- | --- |
| C1 | 100 µF / 25 V | BUS_12V | 12 V 主电源母线储能，缓冲负载电流变化，减轻线缆及供电路径阻抗引起的电压波动 |
| C23, C24 | 100 µF / 10 V each | SW_1V1 | U4 降压输出并联的 200 µF 电容组，滤除纹波，并在交换芯片负载突变时提供瞬态电流 |
| C11, C12 | 22 µF / 25 V each | SYS_5V | 5 V 支路预留焊位，固定空焊 |
| C17, C18 | 47 µF / 16 V each | SW_3V3 | U3 的 3.3 V 输出滤波与瞬态支撑 |
| C7, C13, C19 | 10 µF / 50 V each | Regulator inputs | 各路降压输入去耦，为开关电流回路提供就近电荷 |

三颗圆柱形大电容是 C1、C23 和 C24。标注中的 25 V、10 V 是耐压等级，对应的实际工作电压分别为 12 V 和 1.1 V。三个方形大件 L1–L3 是电感，与输出电容共同构成降压电源的滤波网络。

输出电容同时影响纹波、负载瞬态响应和控制环路稳定性；容量、ESR 与纹波电流额定值需结合样机确认。样机上分别测量 U3、U4 的输出纹波及负载阶跃响应。[TPS54302 数据手册](https://www.ti.com/lit/ds/symlink/tps54302.pdf)

### Validation

以下结果对应顶面供电换面时的工程快照。

- EDA 加载了当时的 206 个组件。换面前后的 847 条焊盘网络映射及六个安装孔一致。
- 新增顶面器件焊盘与现有顶面焊盘无面积重叠。
- 大件包络对项目中的六块 845 核心板 STEP 模型进行 CAD 表面测距，最小间隙约 4.68 mm；母座区域按其包络避让。
- EDA 实际导出中，底面最低点由约 −10.17 mm 变为 −4.00 mm，包含连接器引脚。

当前坐标见 [Backplane PCB](pcb/Backplane.epcb2)，整板布线和 DRC 结果见 [Fabrication](#fabrication)。

## Assembly Models

MECH1–MECH6 使用[核心板 STEP](../models/mci-845-coreboard.step)，MECH8 使用[7020 风扇 STEP](../models/delta-7020.step)。J8 和 J11 分别从本机嘉立创 EDA 模型库加载 `jst-b2b-xh-a.step` 和 `samtec-tsw-112-07-g-d.step`。换机时从[模型目录](../models/)复制这两个 STEP 到新机器的本地库，器件位号和模型姿态以 PCB 工程为准。

## MCI 845 Core Board

核心板装配模型用于底板布置、装配净空检查和 3D 展示。模型保留弹簧扣、散热片鳍片、22 触点连接器和 USB-C 接口，背面的元件和丝印按照片简化。

### Core Board Connector

MCI 845 核心板使用 **SATA 外形的 22 触点连接器**，通过配套转接板引出电源和千兆以太网。它采用核心板自定义针脚分配，**不能按标准 SATA 接线**。

#### Contact Numbering

正对核心板金手指，让 MCI 标识正立、连接器朝上。从最左端开始数，长段依次为 **L01–L15**。越过缺口，短段从 **R01** 重新起算，最右端是 **R07**。

#### Pin Mapping

两张表都从左向右读。Pin# 是核心板金手指编号，Pad 是背板母座的焊盘号，Function 是当前背板设计分配的信号。[TE 1735284-5 母座](https://www.te.com/en/product/1735284-5.html)

##### Long Group

| Pin# | L01 | L02 | L03 | L04 | L05 | L06 | L07 | L08 | L09 | L10 | L11 | L12 | L13 | L14 | L15 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Pad | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| Function | GND | MDI0+ | MDI0− | GND | MDI1+ | MDI1− | GND | MDI2+ | MDI2− | GND | MDI3+ | MDI3− | GND | GND | GND |

##### Short Group

| Pin# | R01 | R02 | R03 | R04 | R05 | R06 | R07 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Pad | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| Function | 12V | 12V | 12V | 12V | RESET | UART TX | UART RX |

长段的 MDI0 至 MDI3 是四对千兆以太网差分线，+ 和 − 表示各对的正端和负端。GND 为地。V2.1 六槽背板的端口分配和直连接法见 [Panel and Ethernet](#panel-and-ethernet)。

短段 VIN 按 12 V 输入设计。UART TX、RX 分别指核心板发送和接收。底板的串口和复位接法见 [UART Console](#uart-console) 和 [Reset and Power Header](#management-header)。

R05（RESET，母座焊盘 3）接地触发核心板复位。外部控制器用开漏输出拉低，释放时切回高阻。此前在运行中的 V2.1 板上记录过 0 V；首件用示波器复核空闲电平和有效复位脉宽。

#### Reference Evidence

本地照片位于 `references/mci-845/sata-interface/`。`05-k001-v2-3-contacts.jpg` 给出触点编号的观察方向，`01-coreboard-and-12v-adapter.jpg` 显示转接板的 `DC12V` 丝印，`02-h845d-adapter-top.jpg` 和 `06-feng-adapter-render-top.jpg` 可见长段到 RJ45 一侧的走线。

长段线序、差分极性和接地触点依据此前记录的 15 针标注特写，特写中的网卡丝印为 RTL8153。照片 03 和 05 分别显示 `MCI_K001_V2_1` 和 `MCI_K001_V2_3`。首件按实际版本核对插合与导通、电源触点和输入电压范围、UART 方向和空闲电平，以及复位脉宽。

器件资料见 [AX88179 数据手册](https://downloads.codico.com/misc/ROHS%202011%2065%20EU%20ab%201.1.2013/Asix/AX88179_Datasheet_v122.pdf) · [Amphenol 22 触点连接器图纸](https://www.amphenol-cs.com/product/sata00102253a.html)。

#### Continuity Mapping

1. 拔下电源和网线，核心板与转接板分离。用转接板母座的可接触焊脚测量。先记录 DC 插座正极、负极及输入保护器件两端各连到哪些触点。用电阻值区分直接连接和经过器件的路径。
2. 读出 RJ45 型号，用该型号的图纸确认板侧引脚、变压器中心抽头、LED 和屏蔽脚。逐一追踪板侧焊脚到 22 触点，必要时再从核心板实际搭载的以太网芯片或其邻近器件交叉验证。变压器同一绕组的两端都可能触发蜂鸣，需用走线或直接到器件焊盘的测量分辨极性。
3. 用原配转接板单独供电，在固定测点验证电源触点电压。剩余触点记录测过的端点、电阻和上电状态。仅凭蜂鸣表没有响，无法确定触点空接。确认电源和地之前，禁止从自制背板向核心板上电。

#### Measurement Record

每块板填一张。测试记录包含核心板版本、转接板版本和 RJ45 型号。将 `—` 替换为确认到的网络与测点，电源触点同时记录电压。

| Long Contact | Net / Test Point | Short Contact | Net / Test Point |
| --- | --- | --- | --- |
| L01 | — | R01 | — |
| L02 | — | R02 | — |
| L03 | — | R03 | — |
| L04 | — | R04 | — |
| L05 | — | R05 | — |
| L06 | — | R06 | — |
| L07 | — | R07 | — |
| L08 | — | | |
| L09 | — | | |
| L10 | — | | |
| L11 | — | | |
| L12 | — | | |
| L13 | — | | |
| L14 | — | | |
| L15 | — | | |

### Onboard UART Pads

`MCI_K001_V2_1` 的 USB-C 旁有三个串口焊孔，实板丝印为 `TX`、`RX`、`GND`。该版本实测中，TX 和 RX 焊孔与金手指均未测得直通。焊孔的逻辑电压、与金手指串口之间的电路关系及启动时是否输出日志仍待确认。

### Assembly Model

[完整核心板 STEP](../models/mci-845-coreboard.step) 以 SATA 插合端面中心为原点，采用竖插姿态。下表尺寸采用板面坐标。

### Dimensions

单位为 mm。由散热片侧俯视，SATA 在上方，USB-C 在下方。原点位于 PCB 左下角，X 向右，Y 指向 SATA，Z=0 为 PCB 上表面。

| Feature | Nominal | Basis |
| --- | ---: | --- |
| PCB length × width | 54 × 48 | 手测 |
| SATA overhang | 4 | 从 PCB 的 SATA 边量至外壳端面 |
| USB-C shell edge to PCB edge | 13 | 正对 USB-C 口、PCB 位于口上方时，量外壳右缘至板右缘。对应模型 X=13 至 X=0 |
| Heatsink body | 37 × 37 | 手测，安装耳伸出本体 |
| PCB top to heatsink base | 4.5 | 手测，量至底座下表面 |
| PCB top to fin tips | 17 | 手测 |
| Diagonal push-pin pitch | 59 | 参考 Radian 37.5004 系列图纸 |
| PCB thickness | 1.2 | 按侧面照片估计 |

散热片沿用实测外形，安装孔中心采用 `(2.50, 3.40)` 和 `(45.50, 43.80)`，单孔位置及孔径按照片和参考件估算。加工前以实物复核孔坐标、板厚与接口开窗。 [Radian 37.5004 系列尺寸图](https://radianheatsinks.com/wp-content/uploads/2025/09/Radian-Catalogue-2026-27.pdf)

Same Sky HSB30-373710 的厂商 STEP 中，鳍片区为 37.4 × 37.4 mm，铝件高 10 mm，扣脚在底座下方约 3 mm。实物对应的铝件高度为 12.5 mm，距板面约 4.5 mm。库件按这两个装配尺寸建模，孔距采用 59 mm。 [Same Sky 尺寸图](https://www.sameskydevices.com/product/resource/hsb30-373710.pdf)

## Delta AFC0712DD-TP10

台达提供 70 × 70 × 20 mm 风扇外形模型，用于检查安装包络和净空。[EDA 装配用 STEP](../models/delta-7020.step)

- [Official product page](https://www.delta-fan.com/technology/AFC0712DD-TP10.html)
- [Official STEP](https://www.delta-fan.com/Download/3D/AFC0712DD-TP10.stp)
- [Official specification and dimensions](https://www.delta-fan.com/Download/Spec/AFC0712DD-TP10.pdf)
- 厂家原件 SHA-256：`176d43193ac46e487a80c248d4c9f870d0f42b157cf80faf3bab40da91c827bf`。

原模型 X/Z 为 70 mm 风框平面，Y = 0–20 mm 为厚度方向。安装孔距为 61.5 × 61.5 mm，孔径 Ø4.3 mm。此四线型号用于机械建模。背板装配采用 12 V 两线风扇，电气接口见 [DC Power](#dc-power)。

## Model Reuse

同一零件的 STEP 入库一次，各工程在「工具 → 3D 模型管理器」中选用模型并核对安装面、角度和高度。公共器件修订后，在需要采用新版本的工程中执行「设计 → 更新工程库」。[3D 模型管理器](https://prodocs.lceda.cn/cn/pcb/tools-3d-model-manager/index.html) · [更新工程库](https://prodocs.lceda.cn/cn/schematic/design-update-project-library/)
