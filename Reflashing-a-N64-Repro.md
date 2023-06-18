First you need to setup the Cart Reader Shield's configuration switches like so:   

![image](https://dl.dropboxusercontent.com/s/z3o707gt6e0pj33/flash_jumper_3V3.jpg?dl=1)   

Double-check that the voltage switch is set correctly to 3.3V for the N64. You should use a 5V/1A phone charger and not your PCs USB port.
For the repro to be re-flashable with the Cartridge Reader you need one of the repros with the Altera Max II CPLD and a Spansion S29GL256N or similar flashrom.
    
Be aware that the games come in different hardware configurations like:   
- Resident Evil 2: 64MB flash, two sram chips and the standard 6102 ultraCIC.   
- Conker's BFD: 64MB flash, one sram chips configured as eeprom and a 6105 ultraCIC.    
- Zelda Master Quest: 32MB flash, two sram chips and a 6105 ultraCIC.   
- and many others    

If possible buy the biggest game available like Resident Evil(sram save) or Conker(16KB eeprom save) so you don't get stuck with a small flashrom.       

Now your Rom needs to be in Z64 file format. You can use Tool64.exe to make sure that this is the case. Also make sure that it has a short and simple filename.    
**The repro cart needs to have the same CIC and save type as the rom you are about to flash. It does not circumvent region locking unless you patched the rom.** 
Furthermore the ultraCIC inside the repro needs to correspond to the region of your console.   

If you buy a repro with a game that saves to Sram like Zelda Master Quest you can save all games that use Sram. 4K and 16K Eeprom or Flashrom won't save on an Sram pcb.   

So you could just buy multiple repros with different CIC chips and save types so you can mix and match depending on the rom you want to flash.  
[Here](http://n64.icequake.net/mirror/www.elitendo.com/n64/usa_boot_save_faq.html) is a list of all the games and their save and cic type. 

### Changing the repro to PAL:   
On the repro pcb there is a solder jumper marked with J1. If you bridge the middle(PIN3) and the lower(GND) pad together then the ultraCIC will be switched to PAL. But make absolutely sure that PIN3 is **not** connected to VCC(red in the picture) by default, if that's the case you need to sever its connection to VCC before you connect it to GND. Check with a multimeter after everything is done and make sure that VCC and GND are not shorted.    
![image](https://dl.dropboxusercontent.com/s/ho90hbwey7qx3n1/palswitch.jpg?dl=1)    

### Patching the rom:    
In case you don't have the needed cic/save combination for your current rom there are also patches/cracks available for certain games that change their CIC to 6102 and sometimes even change the save type. In the goodN64 set those fixed roms are marked with [f1].   

You can also use a program like [MotetIII or paladin](https://web.archive.org/web/20210116055820/http://infrid.com/rcp64/download.php) to replace the cic data between 0x40 and 0xFFF inside the rom so that it corresponds with the CIC installed in your repro, fix the rom entry point and calculate a new checksum.    
But this only seems to work with a few titles. You can use the cen64 emulator to check if a patched rom will boot or not prior to flashing.    

### Reflashing the ultraCIC:    
You can also re-flash the Attiny25 to a different CIC type using an Arduino Uno running [this sketch by Adafruit](https://github.com/adafruit/ArduinoISP).    
Don't forget to connect Pin 9 of the Arduino Uno to Pin 2 of the ultraCIC to provide a clock signal. 

![image](https://dl.dropboxusercontent.com/s/umuau0ctbi1orde/arduinoispreflash.jpg?dl=1)   

![image](https://dl.dropboxusercontent.com/s/dp4804tihn7qeky/cicrepro.jpg?dl=1)   

You don't need to solder the ISP wires to the repro, just sticking them in and applying pressure is enough for a successful flash. Make sure that pin 5 MOSI is not connected to GND on your N64 repro like it was on the very first version as this will prevent the Attiny from being reflashed.     

First read out the Attiny25's current code in binary form. Since you most likely already have the Arduino IDE installed we will use the included avrdude for that.
Just create a *.bat file with this content, you have to change COM6 to whatever COM port your Arduino got assigned:    
`"C:\Program Files (x86)\Arduino\hardware\tools\avr\bin\avrdude.exe" -C "C:\Program Files (x86)\Arduino\hardware\tools\avr\etc\avrdude.conf" -c arduino -P COM6 -b 19200 -p t25 -U flash:r:ultracic_read.bin:r`     
`pause`   

Next compare it to the [file read out from the repro I bought](https://www.dropbox.com/s/m11vm5nx8qpf2ii/ultracic.bin?dl=1) to make sure your Attiny programmer is working.   

To change the CIC type just edit the value at Offset 0x38 with an hexeditor:     
0x60 = 6102   
0x61 = 6103   
0x62 = 6106   
0x63 = 6101   
0x64 = 6105    
0x68 = 7101   
0x69 = 7103   
0x6A = 7106   
0x6B = 7102   
0x6C = 7105   

![image](https://dl.dropboxusercontent.com/s/nfw9vz1wgb6cb34/cictype.jpg?dl=1)   

As an alternative you can also compile the switchable ultraCIC II [from its source code](https://krikzz.com/forum/index.php?topic=3450.0)   

Next create a second *.bat file with this content to perform the flashing, once again you have to adjust COM6 to whatever COM port your Arduino got assigned and also change the filename according to your hex file:     
`"C:\Program Files (x86)\Arduino\hardware\tools\avr\bin\avrdude.exe" -C "C:\Program Files (x86)\Arduino\hardware\tools\avr\etc\avrdude.conf" -c arduino -P COM6 -b 19200 -p t25 -U flash:w:ultracic.bin`     
`pause`     

### Adding an eeprom chip:   
You can also salvage an eeprom chip out of a real N64 game and solder it into your sram repro like that:         

![image](https://dl.dropboxusercontent.com/s/a9m1io3xu7mix54/eeptorepro.jpg?dl=1)    

![image](https://dl.dropboxusercontent.com/s/ebr9oz6adftks4p/eeptorepro2.jpg?dl=1) 

**Bytes at the end of the repro rom:**  
The repros have some bytes added to the end of the rom:   
55 AA 55 AA 55 AA 55 AA 01 08 FF FF FF FF 58 FF // Super Smash Bros(SRAM save 16MB rom)   
55 AA 55 AA 55 AA 55 AA 01 20 00 00 00 00 2F 00 // Resident Evil 2 (SRAM save 64MB rom)   
55 AA 55 AA 55 AA 55 AA EE 08 00 00 00 00 D4 00 // Bomberman 2nd Attack (EEPROM save 16MB rom)   
55 AA 55 AA 55 AA 55 AA EE 10 FF FF FF FF A4 FF // Mario Party 3 (EEPROM save 32MB rom)   
55 AA 55 AA 55 AA 55 AA EE 20 FF FF FF FF BA FF // Conker BFD (EEPROM save 64MB rom)   

Best guess:   
01 = SRAM save  
EE = EEPROM save  
08 = 16MB rom  
10 = 32MB rom    
20 = 64MB rom  

The second last byte is the checksum of the rom (just a simple addition of all bytes in the whole rom besides the checksum byte where you just add 0xFF)   

Speculated:   
04 = 8MB rom   
02 = 4MB rom   
01 = 2MB rom   