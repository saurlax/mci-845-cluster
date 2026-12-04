# MCI 845 Cluster Module

[打开嘉立创 EDA 专业版工程](module-backplane.eprj3)。集群载板与八口千兆交换机模块 lw-sg802 上下叠装，通过排针和排母连接。器件 U1 已放入 [Coreboard 原理图](sch/Module/Coreboard.esch2) 和 [Backplane PCB](pcb/Backplane.epcb2)。

[lw-sg802 尺寸、STEP 与定位图](#lw-sg802)

## Carrier Footprint

载板为 **100.00 × 68.00 mm**，以载板顶视左下角为 (0, 0)。底面 U1 的模块板框为 X=0–68.0212、Y=0.0021–67.9979 mm。

以下 U1 编号方向以散热片侧俯视模块为准。符号 R1 至 R3 对应下边从左到右的三组，R4 至 R6 对应上边从左到右的三组，R7、R8 对应左边从上到下的两组。横组从左向右、竖组从上向下计数，每组 8 针。焊盘按组连续编号 1 至 64，按 DXF 对照组首位。R1–R8 依次对应 DXF 的 P2、P3、P4、P6、P7、P8、P5、P1；新增焊盘 65、66 对应 J2 从下至上的两个孔。从散热片侧看，下边三组从左向右、左边两组从上向下、上边三组从右向左，网线触点均依次为 1、2、3、6、4、5、7、8，对应 A+、A−、B+、B−、C+、C−、D+、D−。底面安装的镜像由 PCB 封装处理。[卖家线序与电源标注](../models/lw-sg802-pinout.jpg)

U1 和 lw-sg802 的板面间距取 **8.0 mm**，使用 M3 铜柱。若模块公针胶座高 2.0 mm、外露裸针长 5.0 mm，针尖距模块板面 7.0 mm。J13／J14 的插深约 3.60 mm，J15–J21 的插深约 3.30 mm。实物裸针为 3.5–4.0 mm 且胶座同为 2.0 mm 时，配 **7.0 mm** 铜柱，名义插深分别为 3.10–3.60 mm 和 2.80–3.30 mm。首件从模块 PCB 的配合面量到针尖，再核对排母可用插深。

载板 3D 视图包括 J2–J21 和三个底面电源器件。J13／J14 分别装在 U1.49–56 和 U1.57–64，采用宇熙精密 **F243-1108A0CMUB2（C20071211）**，2.00 mm 节距，Type 2 交错立贴，塑高 4.30 mm，板上总高 4.60 mm。两个排母的针轴均在 X=65.4304 mm，焊盘为 2.00 × 0.89 mm、外跨 5.40 mm。J15–J20 采用韩下 **HX PM2.0-1x8P ZC（C22438140）**，J21 采用韩下 **HX PM2.0-1x2P ZC（C22465712）**，两型塑高均为 4.30 mm。J15–J20 共用 U1.1–48 的通孔，J21 共用 U1.65／U1.66 的 Ø0.90 mm 通孔。交换模块电源经 J21 供电，单触点额定电流为 1.5 A。连接器本地 STEP 存放在 [models](../models/)，换机时由嘉立创 EDA 的 3D 模型管理器加载。J2–J7、J11、J12、J21 和 C2 的原生导出使用同目录中相应的 -native.step 模型。[C20071211](https://item.szlcsc.com/21399564.html) · [C22438140](https://item.szlcsc.com/24075287.html) · [C22465712](https://item.szlcsc.com/24161947.html)

## Carrier Electronics

[Coreboard 原理图](sch/Module/Coreboard.esch2) · [845 接口定义](../integrated-backplane/README.md#mci-845-core-board)

顶面 J2–J7 分别对应槽 0–5，使用深圳创典 **SATA 7+15F 直立式 SMT 6.5H 短体**，淘宝按该规格采购。22 个主焊盘为 0.63 × 3.20 mm，中心沿用原接口。两侧固定耳焊盘为 2.44 × 2.72 mm，中心距 43.86 mm。左右实钻 NPTH 孔径分别为 Ø1.40／1.00 mm，孔距 37.80 mm。按载板顶视，J2–J4 中心 X=25.085 mm，J5–J7 中心 X=75.385 mm，两列中心 Y 由上到下为 56.00／36.00／16.00 mm。J2–J4 定位孔 X=6.185／43.985 mm，J5–J7 定位孔 X=56.485／94.285 mm，Y 依次为 57.225／37.225／17.225 mm。左列和右列核心板投影分别为 X=0.20–49.50 mm 和 X=50.50–99.80 mm，均在载板范围内。胶体高 6.50 mm，外廓 45.30 × 4.20 mm，针脚朝 −Y 一侧。每槽四对 MDI，槽 0–5 依次接交换模块的通孔排针 P8、P7、P4、P6、P3、P2。模块电源正极 U1.65 接 BUS_12V，负极 U1.66 接 GND。[SATA STEP](../models/module-chuangdian-sata-7p15f-6p5h-short.step)

底面 J9／J10 采用康信达 **DS1128-05-S8B8P（C86577）**，为无屏蔽、无灯、无内置变压器的千兆 RJ45 接口机械件，外壳 20.64 × 15.15 × 13.40 mm，插口朝 +X 并与 X=100.00 mm 板边齐平，封装中心分别为 (81.830, 26.000) mm 和 (81.830, 46.000) mm，中心距 20.00 mm。信号孔径 Ø0.90 mm，交错行距 2.54 mm。两个 Ø3.25 mm NPTH 定位孔位于 X=89.45 mm，孔距 11.43 mm。J9 接 P1，J10 接 P5，每组按 1、2、3、6、4、5、7、8 接 RJ45 触点。千兆 PHY 及变压器在交换模块上，首件验证协商。[C86577](https://item.szlcsc.com/87754.html) · [CONNFLY 图纸](https://datasheet.lcsc.com/datasheet/pdf/db5c499c24715ee4e5029ee14a977c5c.pdf?productCode=C86577)

载板入口为 **12 V／10 A**。J8 采用星坤 **DC-042Z-10A-2.5（C706901）**，插座额定 20 V／10 A，配套插头为 5.5 × 2.5 mm。按载板针号，J8.1 引出中心正极 BUS_12V，对应厂家 3# 的 Ø1.40 mm 镀通圆孔。中心负极 J8.2 和四个外壳槽脚 J8.4–J8.7 均直连 GND。J8.1 孔心为 (86.30, 8.00) mm。J8.2 为 (94.00, 8.00) mm 的 0.80 × 2.40 mm 镀通竖槽，EDA 槽孔参数为宽 2.40 mm、高 0.80 mm、相对焊盘旋转 90°。J8.4–7 的槽中心为 X=89.80／94.50 mm、Y=3.20／12.80 mm。J8.3 为 (97.25, 8.00) mm 的 Ø1.70 mm NPTH。J8.1 的 L4 扩散铜区直接连接左侧三颗电源器件，并通过八颗 Ø0.40／0.75 mm 过孔接入 L3 主电源面。插头及线束按 10 A 选用，整机满载时核对入口温升及最远槽压降。[C706901](https://item.szlcsc.com/744023.html) · [星坤图纸](https://datasheet.lcsc.com/datasheet/pdf/421cf87f4b6489188b9f651e96013262.pdf?productCode=C706901)

左上角顶面 J12 的封装中心为 (2.845, 47.000) mm，接线插头至最近 845 核心板的模型净空为 3.65 mm。J12 为 12 V 风扇端子，采用 JST XH 2P、2.50 mm 直插座 B2B-XH-A(LF)(SN)（嘉立创料号 C158012）。1 脚接 BUS_12V，2 脚接 GND。风扇上电即转，输入电流核算包含风扇的启动电流。J12.1／J12.2 和 J21 对应的 U1.65／U1.66 采用 0.40 mm 花焊盘连接到各自的电源或地铜面，便于手焊。J12 焊盘及孔位来自 **JLCEDA/EasyEDA Official Library**。[嘉立创器件料库](https://jlcpcb.com/partdetail/Jst_SalesAmerica-B2B_XH_A_LF_SN/C158012) · [嘉立创 EDA](https://lceda.cn/) · [EasyEDA](https://easyeda.com/)

J11 采用兴飞 **PZ254V-12-20P（C492427）**，为 **2.54 mm 双排 2×10 直插公针**。载板顶视中心为 (81.135, 64.420) mm，旋转 **0°**。胶体贴载板底面，插针朝 −Z，焊点在顶面。胶体高 2.50 mm，配合针长 6.00 mm，底面总高 8.50 mm，焊脚长 3.00 mm。镀通孔为 Ø1.00 mm，焊盘为 Ø1.60 mm，Pin 1 为 1.60 × 1.60 mm 方盘，中心在 (69.705, 65.690) mm。1–6 脚依次为槽 0–5 RESET，7–8 脚为 GND，9/10 至 19/20 脚依次为槽 0–5 的核心板 TX/RX。RESET 为开漏拉低，主干走 L3，UART 主干走 L2，两组信号从对应内层接入 J11 镀通孔。ZERO 3W 由 USB-C 独立供电，按信号针表用 2.54 mm 母对母杜邦线连接。[C492427](https://item.szlcsc.com/502983.html) · [兴飞规格](https://www.xfconn.com/Product/1761.html)

J11 的 STEP 按兴飞排针的胶体、配合针和焊脚尺寸建立，并以载板底面为安装基准。按 1.647 mm 的载板 STEP 厚度，顶面焊脚露出约 1.35 mm。J8 和 J9／J10 的本地模型以嘉立创库模型为基准，安装面与载板底面 Z=0 mm 对齐，J21 的模型按 4.30 mm 塑高及 2.00 mm 针距建立。[J11 STEP](../models/module-xfcn-c492427.step)

## Stackup and Routing

四层采用 **JLC04161H-7628**，标称板厚 1.6 mm。外层铜厚 35 µm，内层铜厚 15.2 µm，上下 7628 半固化片各 0.2104 mm（Dk 4.4），芯板介质 1.065 mm（Dk 4.6）。L2 铺 GND 并布 UART，L3 铺 BUS_12V 并布 RESET 主干，顶底层铺 GND。[嘉立创叠层](https://jlcpcb.com/impedance)

32 对 MDI 的线宽为 0.19 mm，主干对内边距为 0.16 mm，目标共面地边距至少 0.55 mm。按 7628 介质、阻焊和梯形蚀刻进行二维奇模计算，名义差分阻抗约 99 Ω。S0–S5 的 24 对信号走 L1，P1／P5 的八对从 L4 引出，两个 C 对各经一对信号过孔换到 L1 后接回 RJ45 通孔。L1 MDI 对 L2 UART、L4 MDI 对 L3 RESET 的中心线投影零交叉。J9、J10 下方各新增两颗 GND 缝合过孔，C 对跨桥主段参考 L2 地铜。槽位主干的对间边距保持原布局。[嘉立创阻抗计算参数](https://jlcpcb.com/help/article/user-guide-to-the-jlcpcb-impedance-calculator)

重铺铜后，32 对的最大对内长度差为 0.250 mm，走线距 NPTH 孔壁至少 0.430 mm。MDI_100R 到 GND 铺铜的原生间距规则为 0.60 mm，L1／L4 最小共面地边距为 0.653／0.704 mm。J8.1 的 L4 扩散铜区采用 12 边八方向轮廓，重铺面积为 75.85 mm²，经八颗 Ø0.40／0.75 mm 过孔接入 L3。J5 的四颗电源过孔直连 L3 主电源面，J6 经 L1 短连线连通 L3 的局部电源铜。嘉立创 EDA 检查为 0 飞线、0 DRC 错误、0 ERC 错误，原理图保有 25 条既有 ERC 警告。右侧 GND 过孔栅栏位于 X=99.05 mm，沿 Y 轴按 9 mm 步距布置。

## Hand-Soldered Power Components

D1、C1、C2 集中在 J8 左侧的底面，全部水平放置，按载板顶视坐标朝 +X 的焊盘接 BUS_12V，朝 −X 的焊盘接 GND。三颗器件直接接入同层电源铜和地铜，J8 至保护器件的环路在 L4 闭合。GND 端旁设 Ø0.30／0.60 mm 缝合过孔接内层。D1 的 1 脚为阴极，底面丝印的横杠和 K 标在 BUS_12V 一侧。

| Reference | Part | Package | Center (mm) | Nearest assembly clearance | ZERO 3W clearance |
| --- | --- | --- | --- | --- | --- |
| C2 | Yageo CC0805KRX7R8BB104，C519981，0.1 µF / 25 V，X7R | 0805 | (81.10, 13.35) | 4.45 mm，J9 外壳 | 20.30 mm |
| D1 | 时科 SMBJ13A，C5344642 | SMB | (81.10, 8.80) | 2.00 mm，J8 | 18.42 mm |
| C1 | 国巨 CC1210KKX7R8BB226，C5341638，22 µF / 25 V | 1210 | (81.10, 4.50) | 3.22 mm，下铜柱 | 18.13 mm |

净空按 3D 模型计算。J8 与 C2、D1、C1 保持至少 2.00 mm，右下 Ø5.5 mm 铜柱与三颗器件的最小净空为 2.20 mm。C2 的最上焊盘边缘为 Y=14.03 mm。

C2 为入口高频退耦，C1 为储能焊位。SMBJ13A 的反向工作电压为 13 V。实测热插拔时 U1.65 的峰值和持续时间，并按 12 V 偏压下的有效电容评估 C1。[C5344642](https://item.szlcsc.com/6122070.html) · [C5341638](https://item.szlcsc.com/6114193.html) · [Yageo 0805](https://yageogroup.com/download/specsheet/CC0805KRX7R8BB104)

## Bill of Materials

嘉立创 EDA 导出 BOM 时选 PCB 范围。每块载板有 24 个 PCB 位号，其中 22 个进入默认 BOM（含 C2），D1、C1 为两个选装位号。散件采购按厂家完整料号或已填的立创料号匹配，六块 845、ZERO 3W 和线束按整机用量另备。[立创商城 BOM 配单](https://www.szlcsc.com/bom.html)

## Stacked Assembly

顶面布置六个 SATA 座，底面左侧为 lw-sg802。J11 胶体距顶板边约 1.08 mm，至左侧 lw-sg802 包络及右侧 Ø4.50 mm 铜柱各留约 0.415 mm 的 X 向净空，至 J10 外壳净空约 8.34 mm。RJ45 定位卡脚至相邻 SATA 壳体的模型净空至少 0.706 mm。先装焊 J11，再装 J5 或插入核心板，以便检查焊点。右板边三个插口朝外，J8、J9、J10 的插口中心线分别为 Y=8.00、26.00、46.00 mm。

ZERO 3W 竖放在载板右侧下方，投影为 X=70.00–100.00、Y=3.00–68.00 mm，元件面朝外。对角孔心为 ZERO_BOT (73.600, 6.550) mm 和 ZERO_TOP (96.500, 64.400) mm，均为 Ø2.80 mm NPTH。ZERO_TOP 孔壁距右板边 2.10 mm。两板板面间距取 **25 mm**。ZERO_TOP 推荐使用 **Ø4.50 mm 圆铜柱**，或使用 **对边 4.5 mm 的六角铜柱并将平边朝向 J11**。ZERO_BOT 可使用外径 Ø5.50 mm 铜柱。顶面标识在 J7 丝印横线下沿与 ZERO_BOT 孔顶沿之间垂直居中，上下净空各 0.674 mm。版本字样伸入 Ø5.50 mm 螺钉头投影约 0.063 mm。14 mm 杜邦母头插至胶体后距载板底面 16.50 mm，线束在母头后 4 mm 内向板顶边一侧转出。母头、线束弯折包络和 J10 距 ZERO 3W 的模型净空分别为 5.42、1.61、8.10 mm。[ZERO 3W STEP](../models/radxa-zero-3w-v1.11.step) · [Radxa 硬件资料](https://docs.radxa.com/en/zero/zero3/download)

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
