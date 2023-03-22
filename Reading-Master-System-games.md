### Video of dumping a SMS cartridge   

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/lKF0DX2iYnQ/0.jpg)](https://www.youtube.com/watch?v=lKF0DX2iYnQ)   

### Setup   

To read a Master System cartridge you must set the config switches like this:   
![](https://dl.dropboxusercontent.com/s/5np6jvcv7x6ilvl/flash_jumper.jpg?dl=1)     
 
Next plug the Master System cartridge into the SMS to MD adapter and the adapter into the MD slot of the cartridge reader. Currently only standard cartridges without any special mapper chips nor SRAM are supported.   

The SMS to MD adapter is based on the [design by Raphnet](https://www.raphnet.net/electronique/sms_to_smd/index_en.php). For use with the Cart Reader ignore the SMD footprints on the PCB, the adapter does not need any components. I only bridged R5 to connect the reset line, although I'm not sure if this is even needed. 