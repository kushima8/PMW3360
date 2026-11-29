# **Reex トラックボールユニット(PMW3360ブレイクアウトボード)**

PMW3360を搭載可能な小型のブレイクアウトボードとトラックボールケースなどのセット
トラックボールケースは、34mm用と25mm用の2種類が付属

対応キーボード  

・Reex56、Reex67  
　キット付属のユニットに追加して、左右それぞれ2つ、最大4つまでトラックボールを搭載することが可能  
　※3つ以上搭載する場合は、マイコンをKB2040などに変更が必要（Pro Microでは2つまで）  
・GBC24  
　標準のジョイスティックユニットと交換することで、トラックボール仕様にすることが可能  
　交換後はトラックボール用（trackball）のファームウェアの書き込みが必要  
  
PMW3360 breakout board for trackball/mouse. Compatible with 1.8V - 5.5V Vcc.  

![](https://user-images.githubusercontent.com/58157342/185282034-b1b37cc1-6474-4baf-a6f9-b1038cea2af9.jpg)

# Build Guide

[ビルドガイド（日本語）](documents/buildguide.md)  
[トラックボールケース](stl)  

## Open Json files with EasyEDA.
### ・SCH_PMW3360_Sensor Board.json
### ・PCB_PMW3360_Sensor Board.json

## **BOM**
|Name                       |Value  |Footprint  |Qty    |
|:---:                      |:---:  |:---:      |:---:  |
|C1,C3,C6,C7,C9,C12,C13     |100nF  |0805       |7      |
|C2,C5                      |1uF    |0805       |2      |
|C4,C8,C11,C14              |10uF   |0805       |4      |
|C10                        |4.7uF  |0805       |1      |
|DMOSI,DNCS,DSCLK           |3.3V   |SOD-323    |3      |
|R1                         |52.3k  |0805       |1      |
|R3                         |37.4k  |0805       |1      |
|R4                         |39 Ohm |0805       |1      |
|R5                         |63.4k  |0805       |1      |
|R6,R7                      |10k    |0805       |2      |
|R8                         |30.1k  |0805       |1      |
|U1,U3                      |       |SOT23      |2      |
|PMW3360 + lens             |       |           |1      |
