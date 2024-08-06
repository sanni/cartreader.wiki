V5 of the Open Source Cartridge Reader simplifies the build process even more.    

![ghrehefhfhtht](https://github.com/user-attachments/assets/89349218-86d2-4a2a-8374-7990f83aae2b)
   
It offers several build options:    

- 7-slot (main PCB with integrated GB/GBA + six-slot adapter with NES, FC, SNES, N64, MD, SMS)    

![dwdwaafagf](https://github.com/user-attachments/assets/348595ca-b72c-4a4d-b529-214b2fed14ca)

- 2-slot (main PCB with integrated GB/GBA + a single slot adapter of your choice)    

![image](https://dl.dropboxusercontent.com/s/com76f6zc6inbra/2-slot-hw5.jpg?dl=1)     

- 1-slot (main PCB with integrated GB/GBA)     

![image](https://dl.dropboxusercontent.com/s/bvko07vn8ztc0r5/1-slot-hw5.jpg?dl=1)     

All use the same main PCB:   

![image](https://dl.dropboxusercontent.com/s/xy4tg4ub5ldgtm9/hw5_pcb.jpg?dl=1)     

On the side there are two switches. One turns the OSCR On and OFF and the other selects between 3.3V or 5V.   
Systems that need to be switched to 3V have "(3V)" in their menu name.

![gedswgrrgr](https://github.com/user-attachments/assets/6213a7d3-6b93-41a5-8832-f725c1da0766)

Both the Arduino Mega and the game cartridge will be run at that voltage to ensure proper voltage levels at all times. At the front there is a status LED that blinks during longer operations to signal that the Cart Reader is still doing something.          

![image](https://dl.dropboxusercontent.com/s/j6zibt411cbq94n/hw5_lcd.jpg?dl=1)     

The ![image](https://dl.dropboxusercontent.com/s/4pcfhk04g1uz9ij/green.jpg?dl=1) LCD screen displays all the menus and cartridge infos, the ![image](https://dl.dropboxusercontent.com/s/euhjc8u392emw42/yellow.jpg?dl=1) rotary encoder can be turned left/right and pressed to make and confirm a selection, the ![image](https://dl.dropboxusercontent.com/s/c581ezvzq6sxslj/orange.jpg?dl=1) reset button restarts the Cart Reader and the ![image](https://dl.dropboxusercontent.com/s/00auowgg4jxgkze/blue.jpg?dl=1) SD slot supports FAT, FAT32 and exFAT SD cards. You need to copy the files found in the SD directory of the current release to the root of the SD card.    

The GB, GBC, GBA slot is found at the back.   

![image](https://dl.dropboxusercontent.com/s/0acn5evrjxs6wy4/HW5_gba.jpg?dl=1)     

The Cartridge Reader makes use of the SI5351 Clock Generator to provide a clock signal for SNES SPC7110/SA1/SF Memory/Satellaview cartridges and N64 cartridges with EEPROM saves.    

![image](https://dl.dropboxusercontent.com/s/0yx4z9kqils1pn1/HW5_clockgen.jpg?dl=1)      

Since all cartridge slots are wired in parallel you are only allowed to plug in one cartridge at a time.   

![image](https://dl.dropboxusercontent.com/s/cgh6cry0svg3p4t/badpirate.jpg?dl=1)      

Before dumping a cartridge you should clean the gold contacts with a q-tip dipped in rubbing alcohol until it does not come out black anymore.    

![image](https://dl.dropboxusercontent.com/s/ju1q5g03jvt4iq8/cleancontacts.jpeg?dl=1)

You should also only insert or remove cartridges while the Cart Reader is turned off, and not have any cart inserted while you are doing a firmware update.