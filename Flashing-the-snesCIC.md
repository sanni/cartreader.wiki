The PIC12F629 needs to be flashed with the [snescic-lock-resync.hex](https://github.com/mrehkopf/sd2snes/tree/develop/cic) before soldering it to the [PIC_adapter](https://github.com/sanni/cartreader/tree/master/hardware/cic_adapter) PCB if you want to dump SA1 SNES games. The PIC_adapter PCB has footprints for both the SMD and DIP version.       

![image](https://raw.githubusercontent.com/sanni/cartreader/master/hardware/cic_adapter/PIC_adapter.jpg)     
(If the PIC12F629 is out of stock there is an alternative footprint for the PIC16F630 that needs to be flashed with the [supercic-lock_p16F630.hex](https://sd2snes.de/blog/cool-stuff/supercic))     

### Either buy a preprogrammed PIC     
The easiest way would be to buy the [PIC12F629](http://www.buyicnow.com/it.php?i=114) and the [EEprom programming service](https://www.buyicnow.com/ser.php?i=2) from buyicnow and send them the [snescic-lock-resync.hex](https://github.com/mrehkopf/sd2snes/tree/develop/cic) file via email to buyicnow@gmail.com and ask them to flash the chip for you.    

### Or programm it yourself with a PIC programmer      
- PIC12F629 DIP(PIC_adapter PCB for six-slot-adapter): https://www.ebay.com/itm/373757494608 
- PIC12F629 SMD(single slot SNES adapter): https://www.ebay.com/itm/251894930138
- PICkit: https://www.ebay.com/itm/331524268048    
- TL866: https://www.ebay.com/itm/114618162080    
- K150: https://www.aliexpress.com/item/1005006235544329.html     
- DIY Arduino programmer: https://diyodemag.com/projects/arduino_pic_programmer     

PIC Pinout:   

![image](https://dl.dropboxusercontent.com/s/odla90ty5dgz15t/pickittt.jpg?dl=1)   