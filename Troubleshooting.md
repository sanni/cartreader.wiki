## Slow SD access
Please use an exFAT formatted SD card if you have many files on your SD card and the initial SD access takes more than one or two seconds.

Example: When dumping a SMS cartridge the transition from this screen to the next screen should take ~2 seconds not 15 seconds.
````
SMS Header:
 
Name: TMR SEGA
128KB

Press Button...
````
(2 second pause after pressing the button)
````
Saving to SMS/ROM/TMR SEGA/740/...
ROM Size: 128KB
[*              

````

## Black Screen after updating 
If your OSCR worked fine but stopped working after flashing the latest firmware, chances are high that you have enabled too many modules.
Try with just the defaults to see if this fixes the issue.    
You can see the used space in the compile log in the Arduino IDE:
````
Sketch uses 241652 bytes (95%) of program storage space. Maximum is 253952 bytes.
Global variables use 5582 bytes (68%) of dynamic memory, leaving 2610 bytes for local variables. Maximum is 8192 bytes.
````
95% program storage space seems to be fine 97% is not.

## When is a ROM bad?

A ROM was dumped correctly when the CRC32 was found and the ROM was renamed to no-intro standard.
````
Saving to GB/ROM/ZELDA DIN/780/...
[*******************]
Checksum: FE8F -> OK
CRC32... D7E9F5D7 -> Legend of Zelda, The - Oracle of Seasons (USA, Australia).gbc
Press Button...
````

In contrast a bad dump will trigger a "Not found" after the CRC32 and the LED will turn red. 
````
Saving to GB/ROM/ZELDA DIN_A_7/779/...
[*******************]
Checksum: 46B4 != FE8F
Invalid Checksum
CRC32... 2B99EF7E -> Not found
Press Button...
````
That being said, the databases are not perfect so in rare cases instead of a bad dump it also could be an unknown ROM version or a database error.
Also not all systems have no-intro databases on the SD card yet.

## Cleaning
In case of a bad dump the first thing you should do is to clean the cartridge with rubbing alcohol and a q-tip until the q-tip does not turn black anymore. You can also insert the cartridge repeatably to mechanically clean the cartridge slot.
The game playing fine in a console does not mean it will dump correctly since the OSCR does not perfectly mimics a console.

## Log File
You will find a OSCR_LOG.txt in the root folder of the SD card. This file saves all the output displayed on the screen. If you need to ask for help you should always add at least part of the log file to your post. It holds important info like HW and firmware version.

````
OSCR HW5 V12.4

[+] Game Boy
[+] Game Boy (Color)

HEADER CHECKSUM ERROR

Press Button to
ignore or clean
cart and try again

Title: ZELDA DIN_A_7
Revision: 0
Mapper: MBC5
ROM Size: 32 KB
Save Size: 8 KB

Press Button...

[+] Read ROM

Saving to GB/ROM/ZELDA DIN_A_7/779/...
[*******************]
Checksum: 46B4 != FE8F
Invalid Checksum
CRC32... 2B99EF7E -> Not found
Press Button...
````

## Self Test
If you just soldered the OSCR together there might be some bridged pins. You can run the Self Test to check.
````
Self Test

Remove all Cartridges
before continuing!!!

Press Button...

Testing 1K resistor 
Testing short to GND
Testing short between pins
Error: Pin A12 + D49

Press Button...
````

Video of the Self Test:      
(10K resistor in SNES slot to simulate short-circuit, pin descriptions use the Arduino pin names out of the [schematic](https://github.com/sanni/cartreader/blob/master/hardware/six_slot_adapter/six_slot_adapter_schematic.pdf))

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/HGf1U8dAs9U/0.jpg)](https://www.youtube.com/watch?v=HGf1U8dAs9U)      

Once you know what pins are bridged together you can consult the schematics to find out where they are located on the PCBs.

## Updating to the latest Github code
It might be that the current portable release is behind the active development tree and your issue was already solved in the meantime.  
To update to the latest Github code you can download and extract the current portable release [VXX.X_Portable.zip](https://github.com/sanni/cartreader/releases) and [the latest development tree](https://github.com/sanni/cartreader/archive/refs/heads/master.zip) and then copy all the *.ino files from cartreader-master.zip\cartreader-master\Cart_Reader\ to VXX.X_Portable\Arduino IDE Portable\portable\sketchbook\Cart_Reader\. Then follow the [update guide](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino#to-upload-the-firmware-to-the-cart-reader-please-follow-these-steps).   
If you're on Windows 10 or 11 instead of manually downloading and copying the files you can also use the OSCR tool's Update button.  

## Black Screen (Mega2560 Pro receives power)
If you just get a black screen after turning the OSCR on but the Mega Pro LEDs do light up indicating it does have power then you can change the output to [Serial Monitor](https://github.com/sanni/cartreader/wiki/Serial-Monitor) to get some additional information.    

````
Cartridge Reader
2023 github.com/sanni
SD Error

Press Button...
````

If you then also get an SD error over Serial you need to check the SPI pins D50-D53 both on the Mega Pro and the Main PCB's EXP2 header.   

![984944](https://user-images.githubusercontent.com/19169494/224292109-a7833ac2-7c29-4a3e-8cdc-83fb94f0ac8c.jpg)

## Black Screen (Mega2560 Pro does not receive power)  
If the status LED on main PCB lights up but the display stays dark and the LEDs on the Mega Pro 2560 also don't light up then you might have forgotten to solder the J1 jumper on the back of the main PCB. Note: Only relevant on the initial HW4/5 PCB layout, newer version do not have this jumper.     
 
![68747470733a2f2f646c2e64726f70626f7875736572636f6e74656e742e636f6d2f732f6c66783367676f6270356d7a6966622f7772686761656768616765686167656167652e6a70673f646c3d31](https://github.com/sanni/cartreader/assets/19169494/0e6539af-eaaf-4d6f-81ff-d216edb564f8)

## Seemingly random lock-ups during operation with an empty screen    
This could be a bad Clock Generator, an incompatible SD card or you might have enabled too many modules.     

## N64 not dumping correctly   
The N64 cartridges need a slot with 2.5mm spacing, sadly ever since the beginning of this project there is a problem with aliexpress sellers sending 2.54mm slot instead. A 2.54mm slot will not work without the 3d printed n64sleeve because the pins will be misaligned. 

## N64 eeprom saves not dumping   
The eeprom dumping code does currently not work with repro carts and even with original carts it seems to depend on the Clock Generator, some work some don't.   

## SD card error    
The IDC cables that come with the LCD module are pretty long, so long that they can cause voltage drops and/or signal errors. If you have a weird error like an SD card error with only one of the voltages try another pair of IDC cables or shorten the included ones.    

## Schematics

Main PCB: https://github.com/sanni/cartreader/blob/master/hardware/main_pcb_hw5/main_pcb_hw5_schematic.pdf    
Six Slot Adapter: https://github.com/sanni/cartreader/blob/master/hardware/six_slot_adapter/six_slot_adapter_schematic.pdf    
