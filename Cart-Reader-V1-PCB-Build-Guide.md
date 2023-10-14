**Cart Reader V1 PCB Build Guide**

A) After you have received the printed circuit board you have to separate the the parts. Just use a sharp cutter and a metal ruler to score the PCB where you want to separate it, about 5 passes on both sides on each breaking point should be enough.

![ncrs_01_cut](https://github.com/sanni/cartreader/assets/19169494/823e44fa-2277-4684-b9f7-b1a5eb7676b0)

B) Next use a pair of pliers and carefully snap the PCBs apart. Clean up the edge with your cutter and some sand paper.

![ncrs_02_break](https://github.com/sanni/cartreader/assets/19169494/8182456a-1adf-4832-839c-cc95f44de411)

C) On the N64 adapter you have to solder some SMD parts, a AMS1117 3.3V voltage regulator, a 22uF tantalum capacitor(you can use a 47uF electrolytic cap instead too) and a micro USB port. You also need to close two solder jumpers:
- CLK -> CPU+EEP
- VCCSRC -> N64+AVR

![ncrs_03_smd](https://github.com/sanni/cartreader/assets/19169494/c7d3f02c-3256-4861-b9fc-7741cf51e0ef)

D) On the other side of the adapter install a 1K resistor       

![ncrs_04_res](https://github.com/sanni/cartreader/assets/19169494/76e2a05e-ba78-49bc-a356-dc0366cf09fc)

E) Install both the N64 cartridge and controller pak slots. Some of the pins on controller pak slot are longer, those are the ground pins.     

![ncrs_05_slot](https://github.com/sanni/cartreader/assets/19169494/6a810864-9660-4b62-bbdf-67ca4ae2004a)

F) Put a little bit of hot glue on the back of the micro USB connector to strengthen it. Always be very gently and careful when you insert a USB cable into the connector because they are very easy to break off.     

![ncrs_06_glue](https://github.com/sanni/cartreader/assets/19169494/85e07232-eebe-49fe-9361-bc9b5c7c3d8b)

H) On the cart reader shield solder the SNES slot in place. I like to put the common anode RGB led on the backside so it illuminates the space between the shield and the Arduino and does not shine into your eyes.     

![ncrs_07_back](https://github.com/sanni/cartreader/assets/19169494/119ab9f4-eb47-4c27-ba33-d9f0817ef445)

G) Install the 220 Ohm resistors for the RGB led, the push button and it's 10K resistor and all the male and female pin headers.     

![ncrs_08_front](https://github.com/sanni/cartreader/assets/19169494/f8288052-4859-4516-94ba-b2e81e02edf7)

H) Cart Reader shield in detail     

![ncrs_09_layout](https://github.com/sanni/cartreader/assets/19169494/3f5ba1fa-7586-419a-b5b5-6660fd0eafda)

1) The CLK jumper switches SNES pin 1(CLK) between the clock generators CLK0 output and the CLK pin on the Arduino.    

- Clockgenerator supplies clock signal:    
![detail_1_1](https://github.com/sanni/cartreader/assets/19169494/0a460b3e-cb86-49b9-8713-f91d50e50229)

- Arduino supplies clock signal:    
![detail_1_2](https://github.com/sanni/cartreader/assets/19169494/e1f7c4d0-2c53-49ff-bf79-4d43820fbdd1)

2) The CPU Clock jumper switches SNES pin 57(CPUCLK) between the clock generators CLK1 output and the CPUCLK pin on the Arduino.

- Clockgenerator supplies clock signal:   
![detail_2_1](https://github.com/sanni/cartreader/assets/19169494/f9108a0b-963d-4023-8365-b2f6b0f27436)

- Arduino supplies clock signal:    
![detail_2_2](https://github.com/sanni/cartreader/assets/19169494/83dd4958-3b3e-464a-a6d5-1cf4524f2152)

3) For the RGB led resistors you can use ~220 Ohm resistors, depending on the brightness you want.   
![detail_3](https://github.com/sanni/cartreader/assets/19169494/9d22174f-d658-47a9-82b8-4a2481bafbab)

4) For some SNES cartridges like the SA-1 you might need a [snesCIC](url=https://github.com/mrehkopf/sd2snes/tree/develop/cic) flashed on a PIC12629 microcontroller, the holes above the chip are for a 100nF capacitor.
![detail_4](https://github.com/sanni/cartreader/assets/19169494/d4490880-33cf-47a4-9298-963b0937b087)

5) Here you have two unused pins you can use if you need them    
![detail_5](https://github.com/sanni/cartreader/assets/19169494/7caf1cdb-c4b7-47e3-8036-5480c78718dd)

6) There are at least two variants of I2C OLED screen that have a different pin order, adjust this solder jumper accordingly 

- VCC GND SCL SDA     
![detail_6_1](https://github.com/sanni/cartreader/assets/19169494/865b66e9-7cdc-4896-b4ed-9a54a9c3883b)

- GND VCC  SCL SDA     
![detail_6_2](https://github.com/sanni/cartreader/assets/19169494/2a1d1efb-eb92-4ebf-8d5d-fb161cb280f7)

7) Here you have a little prototyping area, some boards of the same revision have footprints for an alternative power supply instead, in the end I decided that the prototyping area is more versatile.    
![detail_7](https://github.com/sanni/cartreader/assets/19169494/a0e5a07a-09d9-4c23-8489-f17526a7946f)

8) The RGB Led is a common anode, the anode pin is marked with CA on the pcb, I like to install the Led on the underside.    
![detail_8](https://github.com/sanni/cartreader/assets/19169494/14516975-f9b9-4193-b6ae-a0212dafda0c)

9) The SD voltage selector bridges the SD cards 5V and 3.3V rail to bypass the 3.3V regulator on the SD module. 
ATTENTION: You must only bridge this if you are using the Arduino at 3.3V and you get a "SD card Error". NEVER bridge this if you are running the Arduino at 5V or else you might kill your SD card
So if there is a usb or power cable going into the Arduino itself leave it open.
If the usb cable is going into the N64 adapter and NO cable is going in the Arduino itself, then you can close it

Closed, bridged    
![detail_9_1](https://github.com/sanni/cartreader/assets/19169494/1c492070-6e92-4a59-a67c-2add224f7c12)

Open, unbridged    
![detail_9_2](https://github.com/sanni/cartreader/assets/19169494/b2481cac-413a-4cf3-bd66-3d199cf59860)

I) Here you can see how the clocksignals are connected   
 
![ncrs_10_clocks](https://github.com/sanni/cartreader/assets/19169494/03e68247-bccd-4d32-8a9b-1dc8324f19f3)

J) Voltage sources

**5V**
The USB cable is plugged directly into the Arduino. The Arduino runs with 5V. You can use the Serial Monitor or the OLED screen.   
 
![ncrs_11_5V](https://github.com/sanni/cartreader/assets/19169494/7272df78-b6d3-4dab-955a-be7dd812fdaa)

The SD voltage jumper is open/unbridged, so all the way to the right.    
![detail_9_2](https://github.com/sanni/cartreader/assets/19169494/c669d09a-7a45-453b-8931-f652b6025c96)

**3.3V**
The USB cable is plugged into the N64 adapter, NO cable is plugged into the Arduino. The Arduino runs with 3.3V. You can't use the Serial Monitor, you need the OLED screen.   
![ncrs_11_3V3](https://github.com/sanni/cartreader/assets/19169494/56e4b4ea-a283-4351-b3f8-133d9d421f07)

The SD voltage jumper can be closed/bridged, so all the way to the left, if you get an SD error.   
![detail_9_1](https://github.com/sanni/cartreader/assets/19169494/6598e8e3-9dba-4931-9663-bc15241c4e89)




