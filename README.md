# ±12V / ±5V 双极性直流稳压电源 PCB

用 Altium Designer 完成的一块双极性直流稳压电源板：从原理图绘制、PCB 手动布线、Gerber 输出，到菲林底片制作、板料裁剪钻孔、化学腐蚀、焊接与上电测试，走完了一遍手工制板流程。

![菲林底片](images/film.jpg)

## 电路概要

- 四路稳压输出：**+12V、-12V、+5V、-5V**
- 稳压芯片：LM7812 / LM7912（±12V）、LM7805 / LM7905（±5V）
- 整流二极管 1N4007，大容量电解电容滤波（1000µF），0.1µF / 0.33µF 去耦
- 每路带保险丝（200mA）和 LED 指示，板上预留 USB 接口与红外相关器件位置
- 输入 220V 市电，双 12V / 5W 变压器降压，1N4007 桥式整流，1000µF / 35V 电解电容滤波
- 原理图、PCB 图和完整元器件清单见 [`docs/schematic-pcb-bom.pdf`](docs/schematic-pcb-bom.pdf)，参数与制作记录见 [`docs/design-notes.md`](docs/design-notes.md)

![Altium 原理图](images/altium-schematic.jpg)

![Altium PCB 手动布线](images/altium-pcb-layout.jpg)

## 上电测试

通电后万用表实测（照片见 `images/test-*.jpg`）：

| 测量点 | 读数 |
| --- | --- |
| +12V 输出 | **12.06 V** |
| -12V 输出 | **-12.17 V** |
| 5V 输出 | **5.02 V / 5.06 V**（两次测量） |

![+12V 输出实测 12.06V](images/test-plus-12v.jpg)

## 制作流程

1. Altium Designer 建工程、添加元件库，绘制原理图
2. PCB 手动布线（本仓库保留手动布线版），过 DRC 检查
3. 输出 Gerber，打印菲林底片
4. 板料裁剪、雕刻机钻孔
5. 化学工艺腐蚀出线路，清洗、涂助焊
6. 元件焊接，上电测试各路输出电压

## 目录结构

```
├── altium/    Altium 工程（.PrjPcb / 原理图 .SchDoc / PCB .PcbDoc / BOM）
├── gerber/    Gerber 输出（底层铜、底层阻焊、板框、顶层丝印、钻孔文件）
├── docs/      原理图+PCB+BOM 合并 PDF、底层图 PDF
└── images/    工程截图、菲林底片、实物与上电测试照片
```

## 打开方式

用 Altium Designer 打开 `altium/power-supply.PrjPcb` 即可查看原理图与 PCB；`gerber/` 下的文件可直接用于打样或手工制板。

## 说明

本仓库保留工程本身与整理后的制作记录；课程课件、实验指导和报告原件未收录。
