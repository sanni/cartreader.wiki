### Video of dumping a N64 cartridge   

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/qETtbIiGgi4/0.jpg)](https://www.youtube.com/watch?v=qETtbIiGgi4)   

### Setup   
Apply the following switch settings:    

![image][switches_eep]   
(HW4/5 only have the 3V switch)   


### Important: For reading EEPROM saves you will need to have the Adafruit Clock Generator installed.
(Reading/writing Eeprom might not work with repros)  

Furthermore the n64.txt database file needs to be in the root of the SD card.     
Insert the N64 cartridge into the N64 slot and power on the cart reader.    

### fastcrc option:    
Since N64 ROMS are quite big there is an option to dump the ROM and calculate the CRC32 at the same time called "fastcrc". Without it would dump the ROM first and then calculate the CRC32.        
Doing both simultaneously is faster but it does not work with all Cart Reader/Mega Pro 2560/SD card combinations. 
If you have issues dumping N64 ROMs you can disable fastcrc by adding // in front of "#define fastcrc" found under HW CONFIGS in Cart_Reader.ino.   

### Emulator saves:  
If you want to write a savegame from an emulator to the cartridge or if you want to play a savegame from a cartridge in an emulator you might need to [**byte/word swap**][byte_swap] it first.
  - To byte/word swap on Windows, you can download either **Cephiros'** [Save Ram Conversion Utility](https://github.com/sanni/cartreader/discussions/593) or **saturnu's** [ED64-Saveswap][ed64ss_db]. For more details on this tool, you can reference [this post][ed64ss_edf] on the EverDrive Forum.
  - Alternatively, to byte/word swap on any other machine capable of running Python code, check out **ssokolow's** [N64-Saveswap][ssokolow].

[n64_txt]:    <https://raw.githubusercontent.com/sanni/cartreader/master/sd/n64.txt>
[switches_eep]:   <https://dl.dropboxusercontent.com/s/4x16gvsg1kd6rbm/n64_jumper3v3_eep.jpg?dl=1>
[byte_swap]:  <https://retrocomputing.stackexchange.com/questions/16131/what-does-byteswapped-and-bigendian-refer-to-in-the-context-of-video-game-ro>
[ed64ss_db]:  <https://www.dropbox.com/s/1kfzp0cowb0exmc/ED64-Saveswap.zip?dl=1>
[ed64ss_edf]: <http://krikzz.com/forum/index.php?topic=1396.0>
[ssokolow]:   <https://github.com/ssokolow/saveswap>


