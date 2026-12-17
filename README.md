# ±12V / ±5V 双极性直流稳压电源 PCB

用 Altium Designer 完成的一块双极性直流稳压电源板：从原理图绘制、PCB 手动布线、Gerber 输出，到菲林底片制作、板料裁剪钻孔、化学腐蚀、焊接与上电测试，走完了一遍手工制板流程。

![菲林底片](images/film.jpg)

## 电路概要

- 四路稳压输出：**+12V、-12V、+5V、-5V**
- 稳压芯片：LM7812 / LM7912（±12V）、LM7805 / LM7905（±5V）
- 整流二极管 1N4007，大容量电解电容滤波（1000µF），0.1µF / 0.33µF 去耦
- 每路带保险丝（200mA）和 LED 指示，板上预留 USB 接口与红外相关器件位置
- 原理图、PCB 图和完整元器件清单见 [`docs/schematic-pcb-bom.pdf`](docs/schematic-pcb-bom.pdf)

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
└── images/    菲林底片与实物照片
```

## 打开方式

用 Altium Designer 打开 `altium/power-supply.PrjPcb` 即可查看原理图与 PCB；`gerber/` 下的文件可直接用于打样或手工制板。

## 说明

本仓库只保留工程本身与制作记录，课程课件、实验指导和报告原件未收录。
