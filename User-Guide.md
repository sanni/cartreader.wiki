#### The Cart Reader shield for the Arduino Mega features SNES, Megadrive, N64 and GBA/GBC slots all on one pcb.   

### SD Card      

After [downloading and flashing the latest release](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino) you have to copy the files from within the "SD Card" sub folder to the root of your SD card.     
The SD card should be formatted to exFAT with default allocation size starting with version 6.4. For earlier versions format to FAT32 instead.      
You will find the Windows formatting dialog here: This PC -> Right Click on SD card -> Format.    

### Slots     

![image](https://dl.dropboxusercontent.com/s/nc5lblrrf49sgxb/v17_slots.png?dl=1)   

:red_circle: Snes and Super Famicom   
:large_blue_circle: Sega Megadrive/Genesis   
:children_crossing: Nintendo 64  
:recycle: Game Boy, Game Boy Color, Game Boy Advanced    
:large_orange_diamond: SD card  

Never change a cartridge while the Cart Reader is powered on and never insert more than one cartridge at the same time.    

### Power Options

![image](https://dl.dropboxusercontent.com/s/c61hmd5hwgwlc5q/power.png?dl=1)   
:children_crossing: Hardware reset button(only present on some Arduinos)   
:large_blue_circle: USB port, connect to a PC or a mobile phone charger (5V, 1A)    
:red_circle: The barrel plug does not have a function anymore, DO NOT USE!!!     

### Configuration Switches

The little arrow printed on the pcb itself shows the direction the switch needs to be set to be enabled.    
By default all switches should be disabled and only enabled if explicitly instructed to do so.    
![image](https://dl.dropboxusercontent.com/s/z7vaga3nyo2gyji/switches.png?dl=1)   
Voltage select switch, right for 5V, left for 3.3V.   
:children_crossing: 5V devices: SNES, Megadrive, GB and GBC and 5V flashroms like the MX29F032, MX29F1610.   
3.3V devices: N64, GBA and 3.3V flashroms like the MX29L3211.   
:red_circle: Enables a 1K pull-up resistor if set to the right(only needed for N64 eeprom and controller).   
:recycle: Switches the CLK0 line(extension clock) to the clock generator if set to the right.  
:large_blue_circle: Switches the CLK1 line(CPU clock) to the clock generator if set to the right.    

### Buttons

![image](https://dl.dropboxusercontent.com/s/qfavock36xj81ts/buttons.png?dl=1)  
OLED display, all information will be displayed here.   

:recycle: Button 1
- Press once to move the selection down.   
- Double-click to move the selection up.   
- Hold longer to execute current selection.  
- While inside the filebrowser you can go to the next page by moving the selection down once more after you reached the last item on the current page.   
- In a similar fashion you can go back one page by double-clicking while the first item is selected.   
- You can enter a folder by holding button 1 pressed longer.     
- You can go back to the SD's root folder by double-clicking until you reach the first selection of the first page and then double-clicking once more.    

:red_circle: Button 2   
- Press to execute current selection.    
- When in filebrowser mode enters a directory.   