# MCI 845 Cluster Module

[打开嘉立创 EDA 专业版工程](module-backplane.eprj3)。集群载板与八口千兆交换机模块 lw-sg802 上下叠装，通过排针和排母连接。器件 U1 已放入 [Coreboard 原理图](sch/Module/Coreboard.esch2) 和 [Backplane PCB](pcb/Backplane.epcb2)。

[lw-sg802 尺寸、STEP 与定位图](#lw-sg802)

## Carrier Footprint

载板为 104 × 68 mm，以载板顶视左下角为 (0, 0)。底面 U1 的模块板框为 X=0–68.0212、Y=0.0021–67.9979 mm。

以下 U1 编号方向以散热片侧俯视模块为准。符号 R1 至 R3 对应下边从左到右的三组，R4 至 R6 对应上边从左到右的三组，R7、R8 对应左边从上到下的两组。横组从左向右、竖组从上向下计数，每组 8 针。焊盘按组连续编号 1 至 64，按 DXF 对照组首位。R1–R8 依次对应 DXF 的 P2、P3、P4、P6、P7、P8、P5、P1；新增焊盘 65、66 对应 J2 从下至上的两个孔。从散热片侧看，下边三组从左向右、左边两组从上向下、上边三组从右向左，网线触点均依次为 1、2、3、6、4、5、7、8，对应 A+、A−、B+、B−、C+、C−、D+、D−。底面安装的镜像由 PCB 封装处理。[卖家线序与电源标注](../models/lw-sg802-pinout.jpg)

U1 装配板面至模块底面暂取 8 mm，针尖距板面 1 mm。P5、P1 两组使用底面 2.00 mm 单排交错贴片排母，装配位号分别为 J13、J14，暂用 Samtec SMM-108-02-L-S。焊盘与网络归在 U1.49–56 和 U1.57–64，J13、J14 记录装配位置和料号。其余排母暂取钻孔 0.90 mm、焊盘直径 1.45 mm，四角为 3.2 mm 非金属化孔。首件核对端子尾脚、胶座高度及有效插深。[Samtec 排母图纸](https://suddendocs.samtec.com/prints/smm-1xx-xx-xx-s-xx-x-xx-xx-mkt.pdf)

载板 3D 视图包括 J8–J14，以及 U1 的七组直插排母。J15–J20 按 U1.1–48 的六排通孔放置，参考 Samtec SMM-108-01-L-S。底面两针供电排母 J21 参考 Samtec SMM-102-01-L-S，使用 U1.65（BUS_12V）和 U1.66（GND）的现有通孔，间距为 2.00 mm。BOM 料号以实物插合验证为准。SG802 整板 STEP 单独用于叠板装配。连接器 STEP 存放在 [models](../models/)，PCB 通过嘉立创 EDA 本地库加载。换机时，从该目录导入所需模型，再用 3D 模型管理器更新绑定。

## Carrier Electronics

[Coreboard 原理图](sch/Module/Coreboard.esch2) · [845 接口定义](../integrated-backplane/README.md#mci-845-core-board)

顶面 J2–J7 分别对应槽 0–5，按两列三排放置。每槽分配四对千兆以太网 MDI。槽 0–5 依次接交换模块的六组通孔排针 P8、P7、P4、P6、P3、P2。模块 J2 靠右下角安装孔的一针为正极（U1.65），相邻一针为负极（U1.66）。按卖家标注的 5–12 V 输入范围，U1.65 接 BUS_12V，U1.66 接 GND，输入端电压应保持在模块额定范围内。

右侧底面两个千兆 RJ45 网口分别由左侧同高度的贴片排针引出。J9 接 P1（U1.57–64），J10 接 P5（U1.49–56）。每组八脚按 1、2、3、6、4、5、7、8 接 RJ45 触点。插座为 Molex 0855035001，插口朝右。交换模块已集成网络变压器，首件验证千兆协商。[插座图纸](https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/salesdrawingpdf/855/85503/855035001_sd.pdf)

载板入口按 12 V／10 A 设计。J8 为 GlobTek JACK-L-PC-10A-RA(R) 右插式圆形 DC 座（嘉立创料号 C3095430），配套插头为 5.5 × 2.5 mm，插头及线束均按 10 A 选用。1 脚中心正极接 BUS_12V，2 脚外套接 GND，两个电源焊盘分别与对应铜面直连。J8.1 在 L4 使用局部扩散铜区，经八个 Ø0.40／0.75 mm 过孔接入 L3 主电源面。扩散铜区向左延伸，直接接到底面的 D1、C1、C2 正端。J8.4–J8.7 按机械槽脚保留，首件测量各槽脚与 J8.2 的导通。六槽、交换模块和风扇同时启动及满载时，复核入口温升和最远槽压降。[嘉立创器件料库](https://jlcpcb.com/partdetail/GlobTek_Inc-JACK_L_PC_10A_RA_R/C3095430) · [GlobTek 图纸与温升数据](https://www.globtek.com/pdf/manual-datasheets/JACK-L-PC-10A-RA%28R%29.pdf)

左上角顶面 J12 为 12 V 风扇端子，采用 JST XH 2P、2.50 mm 直插座 B2B-XH-A(LF)(SN)（嘉立创料号 C158012）。1 脚接 BUS_12V，2 脚接 GND。风扇上电即转，输入电流核算包含风扇的启动电流。J12.1／J12.2 和 J21 对应的 U1.65／U1.66 采用 0.40 mm 花焊盘连接到各自的电源或地铜面，便于手焊。J12 焊盘及孔位来自 **JLCEDA/EasyEDA Official Library**。[嘉立创器件料库](https://jlcpcb.com/partdetail/Jst_SalesAmerica-B2B_XH_A_LF_SN/C158012) · [嘉立创 EDA](https://lceda.cn/) · [EasyEDA](https://easyeda.com/)

右上角底面 J11 为 1.27 mm、2×10 双排管理接口（FTS-110-01-L-D），排针朝向板下的 ZERO 3W。J11 中心位于上方两孔投影的中点（X=89.05、Y=62.90 mm）。1–6 脚依次为槽 0–5 的 RESET，7–8 脚接 GND，9/10 至 19/20 依次为槽 0–5 的核心板 TX/RX。复位采用开漏拉低。12 条 UART 从槽口焊盘上方的引出孔进入 L2，槽 0 的 TX/RX 以及槽 1 的 RX 从 J5 下方通过。槽 1 RX 在 (80.34, 51.80) mm 附近换到 L1，绕开内层焊盘后接入 J11.12。六条 RESET 主要在 L3。S5_RESET 在 X≈94 mm 处使用一段 10.5 mm 的 L1 跨接，为 J5 的四个 BUS_12V 过孔保留进入 L3 主铜面的通道。18 个 UART 和 RESET 槽口引出孔均为 Ø0.30／0.60 mm。外置 ZERO 3W 由 USB-C 独立供电，通过 20 芯管理线束接入 J11。ZERO 3W 的 2×20 GPIO 针距为 2.54 mm，线束两端按各自针距选配。UART 扩展或选通方式、逻辑电平及线束针表待定。[Samtec FTS](https://suddendocs.samtec.com/catalog_english/fts.pdf) · [ZERO 3W v1.11 尺寸图](https://docs.radxa.com/en/zero/zero3/download)

排母和管理排针的焊盘依据 Samtec 推荐图。[SMM](https://suddendocs.samtec.com/prints/smm-1xx-xx-xx-x-xx-xx-x-xx-footprint.pdf) · [FTS](https://suddendocs.samtec.com/prints/fts-dth.pdf)

## Stackup and Routing

四层采用 **JLC04161H-7628**，标称板厚 1.6 mm。外层铜厚 35 µm，内层铜厚 15.2 µm，上下 7628 半固化片各 0.2104 mm（Dk 4.4），芯板介质 1.065 mm（Dk 4.6）。L2 铺 GND 并布 UART，L3 铺 BUS_12V 并布 RESET 主干，顶底层铺 GND。[嘉立创叠层](https://jlcpcb.com/impedance)

32 对 MDI 采用 0.19 mm 线宽。100 Ω 目标截面采用 0.16 mm 对内边距和至少 0.55 mm 共面地边距。按 7628 介质、阻焊和梯形蚀刻进行二维奇模计算，名义差分阻抗约 99 Ω。S0–S5 的 24 对信号走 L1，其中心线投影与 L2 UART 走线零交叉。P1／P5 的八对信号从 L4 引出，C 对分别经 X≈79.7／82.6 mm 的成对过孔换到 L1。两条跨桥的并行段均取 0.16 mm 对内边距，端部按过孔和 RJ45 焊盘节距扇出。J9 参考面由 (89.10, 31.68) 和 (82.95, 24.95) mm 两颗专用 GND 缝合过孔接地，J10 同样以两颗缝合过孔接入 L2 地。两条 C 对跨桥的中心线投影与 L2 UART 零交叉，跨桥主段均以 L2 地铜为参考。S1／S2／S3 主平行段的对间边距为 0.55 mm 以上，焊盘扇出和弯道处按局部空间过渡。J6／J7 的入口回绕采用更宽的 45° 折线。投产阻抗复核应使用实际走线截面，分别检查 L4 的电源参考面和 C 对换层处的回流。[嘉立创阻抗计算参数](https://jlcpcb.com/help/article/user-guide-to-the-jlcpcb-impedance-calculator)

重铺铜后，32 对走线的最大对内长度差为 0.249 mm，走线到 NPTH 孔壁的最小距离约为 0.452 mm。顶、底层 GND 铺铜到 MDI 走线的最小间距分别约为 0.614 mm 和 0.668 mm。L1 地铜保留四片，最小连通区域约 12.3 mm²。嘉立创专业版检查结果为 0 飞线、0 DRC 错误、0 ERC 错误。ERC 仍有网格与属性匹配警告。

## Hand-Soldered Power Components

D1、C1、C2 集中在 J8 左侧的底面，全部水平放置，按载板顶视坐标朝 +X 的焊盘接 BUS_12V，朝 −X 的焊盘接 GND。三颗器件直接接入同层电源铜和地铜，J8 至保护器件的环路在 L4 闭合。GND 端旁设 Ø0.30／0.60 mm 缝合过孔接内层。D1 的 1 脚为阴极，底面丝印的横杠和 K 标在 BUS_12V 一侧。

| Reference | Part | Package | Center (mm) | Nearest assembly clearance | ZERO 3W clearance |
| --- | --- | --- | --- | --- | --- |
| C2 | Yageo CC0805KRX7R8BB104，C519981，0.1 µF / 25 V，X7R | 0805 | (85.10, 13.35) | 3.31 mm，J9 外壳 | 13.87 mm |
| D1 | MDD SMBJ13A，C364295 | SMB | (85.10, 8.80) | 2.00 mm，Ø6 mm 铜柱包络 | 10.88 mm |
| C1 | KEMET C1210C226K3RAC7210，C1864341，22 µF / 25 V | 1210 | (85.10, 4.50) | 2.75 mm，Ø6 mm 铜柱包络 | 10.72 mm |

净空取器件最大包络到 J8／J9／J10、六块 845 核心板、lw-sg802、ZERO 3W 和铜柱包络的最小距离。D1 外轮廓距右下铜柱孔心 **5.00 mm**，三颗器件的焊盘距 J8 外壳至少 **2.52 mm**。C2 的最上焊盘边缘为 Y=14.03 mm。

C2 为入口高频退耦，C1 为储能焊位。SMBJ13A 的反向工作电压为 13 V。实测热插拔时 U1.65 的峰值和持续时间，并按 12 V 偏压下的有效电容评估 C1。[MDD TVS](https://www.mdddiodes.com/product/tvs-diode-smb-do-214aa-series-smbj13a/) · [KEMET 1210](https://search.kemet.com/component-documentation/download/specsheet/C1210C226K3RAC7210) · [Yageo 0805](https://yageogroup.com/download/specsheet/CC0805KRX7R8BB104)

## Bill of Materials

嘉立创 EDA 导出 BOM 时选 PCB 范围。每块载板有 24 个 PCB 位号，其中 22 个进入默认 BOM（含 C2），D1、C1 为两个选装位号。散件采购按厂家完整料号或已填的立创料号匹配，六块 845、ZERO 3W 和线束按整机用量另备。[立创商城 BOM 配单](https://www.szlcsc.com/bom.html)

## Stacked Assembly

顶面布置六个 SATA 槽，底面左侧为 lw-sg802。J11 在右上角底面沿上板边横放，中心为 (89.05, 62.90) mm。右板边三个插口朝外，J8、J9、J10 的中心线分别为 Y=8、26、46 mm。J8 的插口面靠右板边 X=104 mm。[FFSD-10 装配图](https://suddendocs.samtec.com/prints/ffsd-xx-x-xx.xx-01-x-x-xxx-mkt.pdf)

ZERO 3W 竖放在载板右侧下方，板框在载板顶视图中的投影为 X=74–104、Y=1.5–66.5 mm。载板底面到 ZERO 3W 朝内板面的间距先取 18 mm，ZERO 3W 元件面朝外。文档层标出 ZERO 3W 板框和孔位投影。载板用左侧两颗铜柱固定 ZERO 3W，两个 Ø2.8 mm 非金属化孔的坐标为（77.60，5.05）与（77.60，62.90）mm。右侧孔位保留为定位参考。装配时复核 J11 线束弯折、插头尾套、DC 插拔支撑和 USB-C 出线空间。[ZERO 3W STEP](../models/radxa-zero-3w-v1.11.step) · [Radxa 硬件资料](https://docs.radxa.com/en/zero/zero3/download)

## lw-sg802

[STEP 装配模型](../models/lw-sg802.step) · [卖家定位 DXF](../models/lw-sg802-position.dxf)

模型单位为 mm。按尺寸图从散热片侧俯视，原点位于 PCB 底面中心，X 向右，Y 向上；公针朝模块自身的 −Z。安装时模块翻面，公针向上插入载板底面的排母，散热片朝下。

| Feature | Dimensions (mm) | Basis |
| --- | --- | --- |
| PCB | 68.0212 × 67.9958 | DXF 板框中心线 |
| Mounting holes | 中心距 62.4332 × 62.3824，孔径 3.20 | DXF H1–H4 钻孔 |
| Port headers | 上、下边各三组，左边两组，每组 8 针，间距 2.0 | DXF P1–P8，另有 J2 两针，间距 2.0 |
| Pin projection | 模型从板底到针尖 7，含 2 高的胶座 | 商品图标注针长 7，测量基准待核 |
| Component heights | 板厚 1.6，散热片高出板面 9 | 布局估值 |

板框与孔位取自 DXF 顶面视图，以板框中心为局部原点。P1–P8、J2 与 H1–H4 按各自钻孔坐标建模。右边缘 LED1–LED8 和 D1 的双孔属于模块上的指示器。板间距、插针伸出量、散热片高度和 J2 的装配方向以实物核对。
