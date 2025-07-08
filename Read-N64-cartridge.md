### Video of dumping a N64 cartridge   

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/qETtbIiGgi4/0.jpg)](https://www.youtube.com/watch?v=qETtbIiGgi4)   

### Setup   
Apply the following switch settings:    

![image](https://dl.dropboxusercontent.com/s/4x16gvsg1kd6rbm/n64_jumper3v3_eep.jpg?dl=1) ![3vhw5](https://github.com/user-attachments/assets/c6203239-f635-419a-8259-7c7a9db9736f)
   

### Important: For reading EEPROM saves you will need to have the Adafruit Clock Generator installed.
(Reading/writing Eeprom might not work with repros, calibrating the clock generator helps a lot with repros)  

Furthermore the n64.txt database file needs to be in the root of the SD card.     
Insert the N64 cartridge into the N64 slot and power on the cart reader.    

### fastcrc option:    
Since N64 ROMS are quite big there is an option to dump the ROM and calculate the CRC32 at the same time called "fastcrc". Without it would dump the ROM first and then calculate the CRC32.        
Doing both simultaneously is faster but it does not work with all Cart Reader/Mega Pro 2560/SD card combinations. 
If you have issues dumping N64 ROMs you can disable fastcrc by adding // in front of "#define fastcrc" found under HW CONFIGS in Cart_Reader.ino.   