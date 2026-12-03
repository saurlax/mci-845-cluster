# MCI 845 Cluster

用六块 MCI 骁龙 845 核心板组成一个桌面集群。底板有集成 RTL8370N 交换芯片和使用 lw-sg802 交换模块两种设计，各自维护原理图、PCB 和打样状态。[底板工程](hardware/README.md)

## Repository Layout

| Directory | Contents |
| --- | --- |
| [hardware](hardware) | 集群底板的原理图、PCB 布局和嘉立创 EDA 工程 |
| [software/controller](software/controller) | Slot 0 上运行的集群管理软件和部署配置 |
| [docs](docs) | [系统架构](docs/architecture.md)、[组装](docs/assembly.md)和[上电调试](docs/bringup.md) |

## Fabrication and Reproduction

每次送厂打样用 Git 标签记录对应的设计版本，并在 GitHub Releases 附上 Gerber、贴片 BOM和贴片坐标。发布说明记录 PCB 修订号和验证过的核心板固件版本。

核心板固件和刷机工具见 [mci-845-firmware](https://github.com/saurlax/mci-845-firmware)。集群形态参考 [Sipeed NanoCluster](https://wiki.sipeed.com/hardware/zh/cluster/NanoCluster/index.html)。
