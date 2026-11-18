# B-HM-6E00-24V

基于先楫 HPM6E80（双核 RISC-V 600MHz）的 48V 双电机驱动方案开发板，交付完整设计方案（原理图 + PCB + 板级支持包 + 应用例程）。主控资源：16M QSPI Flash，无 SDRAM。硬件 V1.0 已出图，软件 BSP 已接入 SDK 并编译验证；ADC 8 个采样引脚通道号经官方数据手册逐球核对正确，CAN0 引脚已勘误修正。

> 状态：开发中（硬件 V1.0 已出图，软件 BSP 已接入 SDK 并编译验证）｜文档更新：2026-11-12｜待定型处标注 TBD

- 产品线：方案开发板（B）
- 产品编码：B-HM-6E00-24V（B=方案开发板线，HM=HPM 系列，6E00=芯片型号，24V=供电电压规格码；实际供电 48V，编码沿用不改）
- 适用客户：需要快速出电机产品的公司研发团队，以及电机驱动方向的个人开发者

## 功能特性

| # | 功能 | 说明 |
| --- | --- | --- |
| 1 | 双电机驱动参考设计 | 12 路 PWM 半桥，交付原理图 + 驱动源码 + 应用例程（bldc_block / bldc_hfi / foc）；已实现，软件已接入 SDK |
| 2 | 电流采样 | 每台电机 U/V 相 + 母线 IBUS 三路（运放放大进 ADC0/ADC1），W 相软件重构；另含温度与母线电压采样（ADC2_CH0 / PF27 电阻分压）；已实现，通道号经数据手册逐球核对 |
| 3 | 编码器接口 | 双路 QEI/HALL（QEIV2），已实现 |
| 4 | EtherCAT 从站 | 2×RMII 端口（P0 入 / P1 出）+ EEPROM（I2C1，PA12/13）；ecat_io / cia402 / eoe / foe 例程；过程数据 IO 2 入 2 出映射到真实引脚；ecat_io 已编译通过（2026-11-12） |
| 5 | CAN0 | MCAN0，PC00(TXD) / PC01(RXD)，2026-11-12 勘误后与硬件一致；软件已修正，待实测，注意与 UART0 复用 |
| 6 | 制动电阻控制 | PB08（GPTMR4_COMP_1）PWM 占空比控制，已实现 |
| 7 | 指示灯 | RUN/ERR 软件点灯 + LINK_ACT 硬件指示，已实现 |

已明确不做/注意：板上无调试串口（全原理图未接任何 UART 收发器，printf 无输出，烧录/调试走 FT2232）；W 相电流靠软件重构（硬件只有 U/V 两相采样）；跑电机例程须用本板 ADC 宏映射，勿沿用其它板卡通道号。

## 硬件接口（对外接口与接线）

### 供电要求

| 项目 | 规格 |
| --- | --- |
| 供电电压 | 48V（2026-11-12 确认，母线采样网络名 V_48V） |
| 电流 | TBD |
| 接插件型号 | TBD |
| 母线电压采样 | ADC2_CH0（PF27）电阻分压 |

### 对外接口总览

| 接口 | 类型 | 端子/引脚 | 电气规格 | 说明 |
| --- | --- | --- | --- | --- |
| EtherCAT | 2×RJ45（P0 入 / P1 出） | MCU 侧 2×RMII + MDIO/MDC（PA30/31）+ REFCLK（PA09） | 100M 全双工 | PHY 复位 PA10；LINK_ACT 走 ESC CTR3/CTR0；EEPROM 挂 I2C1（PA12/13） |
| CAN0 | TBD（收发器在通信页，端子 TBD） | PC00(TXD) / PC01(RXD) | TBD | 2026-11-12 勘误：硬件接 PC00/PC01，软件已同步；PC00/PC01 复用 UART0，调试串口勿再配到这两脚 |
| 电机接口 ×2 | 三相 U/V/W + HALL | 端子 TBD | 48V 母线驱动 | U/V 两相电流采样 + 母线 IBUS；W 相无采样电阻，电流靠软件重构 |
| 过程数据 IO | 2 入 + 2 出 | IN0=PE25、IN1=PE24；OUT0=PE23、OUT1=OUT2=PE20 | TBD | 对应 EtherCAT 过程数据位 |
| 调试口 | ⚠ 板上无调试串口 | 无 | — | 全原理图未接任何 UART 收发器，printf 无输出；烧录/调试走 FT2232（SWD/OpenOCD） |
| 制动 | 制动电阻控制 | PB08（GPTMR4_COMP_1） | TBD | PWM 占空比控制 |
| LED | RUN / ERR / LINK_ACT / SYS | PE00 / PB24 / PA15 / PA11 | — | RUN、ERR 由软件点灯（两脚均只支持 ESC0_CTR_4，无法分别硬件驱动） |

> 电流采样通道映射（跑电机例程请用本板宏映射，勿沿用其它板卡）：M0 全在 ADC0：IU=CH9 / IV=CH1 / IBUS=CH10；M1 全在 ADC1：IU=CH5 / IV=CH4 / IBUS=CH0；母线电压采样 ADC2_CH0（PF27）。

### 接线步骤

1. 接 48V 电源（端子 TBD，母线采样网络 V_48V）；电流、接插件型号 TBD
2. EtherCAT 网线接 P0（IN），级联下一级从站接 P1（OUT）
3. 接电机三相 U/V/W + HALL 到电机接口 ×2（端子 TBD）：U/V 带采样，W 相靠软件重构
4. 过程数据 IO：输入 IN0=PE25、IN1=PE24；输出 OUT0=PE23、OUT1/OUT2=PE20
5. （可选）CAN0 接 PC00(TXD) / PC01(RXD)，注意与 UART0 复用，勿配置为调试串口
6. 烧录/调试：FT2232 调试器（SWD/OpenOCD），板上无调试串口

### 指示与保护

- LED_RUN（PE00）/ LED_ERR（PB24）：软件驱动（读 ESC 状态后点亮），ESC 硬件直驱已关闭
- LINK_ACT：EtherCAT 链路活动指示，由 ESC CTR 信号直接驱动
- 其它 LED：SYS=PA11
- 保护：TBD（过流/过压/过温保护行为定型后补；ADC 已备温度与母线电压采样通道）

## 软件接口与协议

| 协议/接口 | 说明 |
| --- | --- |
| EtherCAT 从站 | ecat_io / ecat_cia402 / ecat_eoe / ecat_foe 例程；SSC 协议栈；过程数据 IO 已映射到 PE23/20/25/24 |
| CAN0 | MCAN0，PC00/PC01（init_can_pins 已修正） |
| 电机控制 | bldc_block / bldc_hfi / foc 例程；宏映射 M0 用 ADC0（IU=CH9、IV=CH1、IBUS=CH10），M1 用 ADC1（IU=CH5、IV=CH4、IBUS=CH0） |
| 编码器 | QEI/HALL 双路（QEIV2） |
| SDK 接入 | 方式 A：板级包拷入 hpm_sdk/boards/hpm6e00mc；start_gui.exe 选板生成工程 |

通信协议与命令：

- EtherCAT：CiA402 / EoE / FoE 按例程支持范围，对象字典与命令表定型后填
- CAN：应用层协议 TBD

## 快速上手

1. 接线：48V 电源（端子 TBD）→ EtherCAT 网线接 P0 →（可选）CAN0 / 电机 / 过程数据 IO
2. 上电与烧录：FT2232 调试器 + start_gui.exe（烧写需 flash_xip 镜像，ram 镜像只能调试不能直接烧）
3. 运行验证：ecat_io 例程已在 2026-11-12 编译通过（SES）；板上无调试串口，验证靠 EtherCAT 主站（如 TwinCAT）扫描从站或 LED 状态
4. 电机验证：跑 bldc_block / foc，电流采样口径按 U/V + IBUS 配置，W 相靠软件重构
5. 详细步骤见《HPM6E00MC 自定义板接入 hpm_sdk 与工程生成使用指南》

## 相关文档

设计文档（设计细节与原理图说明）以及《HPM6E00MC 自定义板接入 hpm_sdk 与工程生成使用指南》位于原金山云文档同目录；本仓库 README 由「功能描述」与「软硬件接口说明」合并整理。
