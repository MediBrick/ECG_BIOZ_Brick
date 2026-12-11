# Bio Impedance and Bio Potential

<a href="./assets/pictures/ECG_BIOZ_Front_Closed_without_Plugins.jpg" target="_blank" style="float: right; margin-left: 20px;">
  <img src="./assets/pictures/ECG_BIOZ_Front_Closed_without_Plugins.jpg" style="width: 500px;">
</a>

The BIOZ and ECG MediBrick uses the MAXIM [MAX30001G](datasheets/max30001g.pdf) analog front end (AFE). It's a modern IC with a "waver level packaging" foot print which makes is difficult to solder and requires precise PCB manufacturing.

The MAX30001G can measure:

- Biopotential
  - ECG (waveform)
  - R-R Time (heart rate and heart rate variability)
- Bioimpedance
  - Resp (respiration rate)
  - GSR (galvanic skin response, stress level)
  - EDA (electro dermal activity)

In [MAX3001G](MAX30001G.md) we summary capabilities from the datasheet.

For general consideration of bio impedance design and safety: [Analog Devices: Bio-Impedance Circuit Design for Body Worn Systems"](https://www.analog.com/en/resources/analog-dialogue/articles/bioimpedance-circuit-design-challenges.html)

## Costs &#36;

| Item        | Quantity at Purchase | Costs  | Source            | Cost per Brick
|---                          | ---  | ---    | ---               | ---
| Microcontroller             |  1   | $17.5  | [Adafruit](https://www.adafruit.com/product/5477)          | $17.5
| Display                     |  5   | $13    | [Amazon](https://a.co/d/1QH0Ab9)            | $3
| Button                      | 25   | $9     | [Amazon](https://a.co/d/8KAuTwC) | $0.5 
| Battery                     |  1   | $10     | [Adafruit](https://www.adafruit.com/product/258)        | $10
| PCB                         |  5   | $145.80 | PCBWay            | $29
| Parts and Assembly          |  5   | $186.42 | PCBWay            | $38
| Assorted Wires              |8m    | $15    | [Amazon](https://a.co/d/58djefc) | $1
| Assorted Screws and Nuts    |100   |  $7    | Amazon            | $0.05
| Assorted 3D printed parts   |      |        |                   | $3
| ECG 3.5mm cables | 1  | $5.50 | [Sparkfun](https://www.sparkfun.com/products/12970) | $5.50
| Electrodes (consumable) | 100 | $25 | [Amazon](https://a.co/d/85M2rC2) | $ 1
|                             |      |        |                   |
| **Total**                   |      |        |                   | **$110**

Electronic components are $20 per board. Because of WLP foot print of MAX30001G the PCB is significantly more expensive than the other PCBs.

## Test Software &#128187;

Main Program:

- MAX30001G in the examples folder of the [MAX30001G Driver](https://github.com/uutzinger/Arduino_MAX30001G)

- Testsoftware is located in the same folder but most of its functionality is integrated into the main program

## Electronics Design &#128268;

<a href="KiCad/Impedance_Potential_Schematic.pdf" target="_blank">
  <img src="KiCad/Impedance_Potential_Schematic.png" style="width: 400px;">
</a>
<a href="KiCad/Impedance_Potential_Layout.pdf" target="_blank">
  <img src="KiCad/Impedance_Potential_Layout.png" style="width: 300px;">
</a>

The following files are needed for PCB manufacturing and assembly at PCBWay.

- [Bill of Materials](KiCad/Impedance_Potential_BOM.xlsx)
- [Manufacturing Files](KiCad/pcbway_production/2026-08-28-10-35-43/Impedance_Potential.kicad_pcb_gerber.zip)
- [Pick and Place](KiCad/pcbway_production/2026-08-28-10-35-43/Impedance_Potential.kicad_pcb_positions.csv)

## 3D Printed Parts &#9881;
These are the links to the OnShape Design files, which you can edit and modify if you have an OnShape account (OnShape has free academic accounts).

- Medi Brick
  - [Brick Top / Board](https://cad.onshape.com/documents/ebcdcbc3e7eb802e05aa7127/w/92c7f2c4a3604ac0392e9e89/e/23d2cedb30284d3e07ce3fd7)
  - [Brick Bottom / Microcontroller](https://cad.onshape.com/documents/3fee40e68f3fb61ffdb812bb/w/65bb78ada38672d141a5d154/e/0ff82183503e2fd6c450e151)
  - [Brick Assembly](https://cad.onshape.com/documents/11cbfe9c3c739b6e8ecbf3d7/w/989b564ecd7f6d069e643ac0/e/85542f706be8cc7554218e8d)
  - [Impedance Potential Interface Plate](https://cad.onshape.com/documents/4b23bdc1fe41aa5490b46d9c/w/fd4737f6a1ca7fbcd3b1d7f7/e/89122d5ddac798ebf451ad60)

## PCB Manufacturing Instructions &#128736;
When ordering at PCBWay:

Standard PCB
- Single pieces
- 70x70mm
- 2 layers
- FR-4, TG 150-160
- Thickness 1.6mm,
- Min track spaceing 3/3mil (because of MAX30001G footprint)
- Min hole size 0.2mm
- No edge conenctors
- Surface Finish ENIG, 1U"
- Via process: Tenting Vias
- 1 oz Cu

Assembly Service
- Combo if you provide MAX30001G chip, otherwise Turnkey
- Single Pieces
- Top side

Other Parameters
- Number of unique parts 23
- Number of SMD parts 60
- Number of BGA/QFTP parts 0
- Number of Throughole parts 0

Customized Services and Advanced Options
- leave as is

## Assembly Instructions &#128736;
[Instructions](./Assembly.md)

## Calibration
For BIOZ calibration a custom circuit board was developed that allows measuring known impednaces. The PCB is located in Impedance_TestBoard folder.

## MAX30001G Design

### Block Diagram of MAX 30001G

<a href="assets/Blockdiagram.png" target="_blank">
  <img src="assets/Blockdiagram.png" style="width: 800px;">
</a>

### External Configuration Options

<a href="Design.svg" target="_blank">
  <img src="Design.svg" style="width: 500px;">
</a>

We have the following external connectors:
- ECG, 3,5mm audio
    - ECG_N (middle of plug) e.g. left arm
    - ECG_P (proximal side of plug) e.g. right arm
    - VCM/ECG_GND (common mode) (tip of plug) e.g. leg

- Impedance, 3.5mm audio
    - BI_N
    - BI_P
    - GND (tip of plug)

- Driver, 3.5mm audio
    - DRV_P
    - DRV_N
    - GND (tip of plug)

#### Options
- We can operate the board to measure ECG or Impedance or both. 
- We can operate the board to use only two leads, four leads or six leads. 
    - 6 leads ECG on ECGP & ECGN, BIOZ on BINP & BINN and DRV on DRVP & DRVN
    - 4 leads ECG on ECGP & ECGN, BIOZ on BINP & BINN
    - 2 leads ECG, BIOZ, DRV on ECGP & ECGN
- We can configure the board to measure impedance of a calibration resistor that is soldered onto the board (100 Ohm).

#### Component Values

Typical values and conditions of external components

Name      | select Values | alternative Values  | Comment
----------|---------------|---| --------
ESD Protection | ESD7551N2T5G | optional | already built in and none on eval kit or protocentral
---|---|---|---
C_ECG     | 2.2nF | optional        | datasheet, eval kit
C_ECG-G   | 10pF  | optional        | datasheet, protocentral
R_ECG     | 51k   | 51k, 200k Ohm   | 0, 200k shown in datasheet (200k when ECG conencted with BIOZ), 51k protocentral, 0 Ohm evaluation kit
R_ECG-B   | bypass | 47k            | evaluation kit
C_ECG_B   | bypass | 47nF           | evaluation kit
ECG_UNBAL | close  | open           | if closed assumes balanced electrodes
---|---|---|---
EP_EN     | open  | closed          | if closed disable ECG
EP_BP     | open  | closed          | impedance and ECG is on different plug if open
EN_BN     | open  | closed          | impedance and ECG is on different plug if open
---|---|---|---
C_BIN     | **47pF**  | DNP         | datasheet, DNP eval & protocentral
C_BIN_G   | **10pF**  | DNP         | datasheet, DNP eval & protocentral
R_BIN     | 0 Ohm     | 0, 200 Ohm  | 200 protocentral ECGN to BIN, 0 eval
R_BIP     | 0 Ohm     | 0, 200 Ohm  | 200 protocentral ECGP to BIP, 0 eval
R_CAL     | 100 Ohm   | DNP         | evaluation kit
---|---|---|---
BP_BN     | open  | closed          | if closed disable BioZ
RP        | open  | closed          | if closed no external impedance
RN        | open  | closed          | "
---|---|---|---
BP_DP     | open  | closed          | impedance and driver on different plug
BN_DN     | open  | closed          | impedance and driver on different plug
---|---|---|---
C_DRV     | 47nF | 220nF            | 47nF protocentral, 47nF evaluation kit
---|---|---|---
R_VCM     | 10k needs to meet common mode injection limits IEC 60601-1:2005, 8.7.3 | 0,200k | 10k protocentral, evaluation kit has buffer driver circuit or 10k, 200k datasheet
C_VCM     | 10uF | 10uF required    | 10uF protocentral, 10uF datasheet
R_VCM-B   | none | 51k              | none protocentral & evaluation kit
C_VCM-B   | none | 47nF             | none protocentral & evaluation kit
VMC_UNBAL | none | open             |

