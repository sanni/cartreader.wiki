***
Important: This does currently not work!
***

## 27C322 Eprom adapter PCB:   

![image](https://dl.dropboxusercontent.com/s/0siq2s9yxaxk87y/68747470733a2f2f646c2e64726f70626f7875736572636f6e74656e742e636f6d2f732f333575797661306438707868626b6f2f3237433332322e6a70673f646c3d31.jpg?dl=1)   

Parts:   
- PCB([27c322_adapter.zip](https://github.com/sanni/cartreader/tree/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/pcb/adapters), 1.2mm thickness)    
- 2x 12V Step-up converter: https://www.ebay.com/itm/201919379310    
- 1x 10K resistor (through-hole)   
- 1x 1K resistor (through-hole)   
- 1x 10K resistor (SMD 0805)   
- 1x NPN 2N2222 transistor (through-hole)   
- 48 Pin ZIF Socket   
   
Salvage the parts from the two step-up converters and build the PCB like this:   

![image](https://dl.dropboxusercontent.com/s/kogu0h431p3hshx/68747470733a2f2f646c2e64726f70626f7875736572636f6e74656e742e636f6d2f732f65356d3967756a7768726f676266632f3237433332325f616461707465722e6a70673f646c3d31.jpg?dl=1)   

***
Important: The EPROM flashing code is incomplete. Setting/resetting margin mode is missing. Margin mode is needed for long time data retention. Therefore it should be considered non-working in its current form. 
***

First you need to ensure that the Cart Reader is powered by either a good USB port or a high-quality 5V phone charger with 1A or 2A but beware cheap Chinese phone chargers do not work while an Amazon branded 5V/1A does. So it really depends on the quality.     
Also be aware when just powered by the battery module it does not flash reliably.   

![](https://images-na.ssl-images-amazon.com/images/I/51FY6qmN3QL._SY355_.jpg)  

Then set up the Cartridge Reader's jumpers like so.     

![](https://dl.dropboxusercontent.com/s/5np6jvcv7x6ilvl/flash_jumper.jpg?dl=1)   

Insert the 27C322 into the EPROM adapter positioned all the way to the left.    

![image](https://dl.dropboxusercontent.com/s/35uyva0d8pxhbko/27C322.jpg?dl=1)      

Flip the two SMD switches on the adapter both to the bottom position.    
Now plug the EPROM adapter into the cart reader so that the 27C322 EPROM is facing towards you.       
 
In the main menu first select "Flashrom Programmer" and then choose "Eprom adapter".  
To program the EPROM it needs to be erased with a UV EPROM eraser before inserting it into the Cart Reader, then do a blank check to ensure the erase was successful and finally select write to flash it with your ROM.   
While writing a rom to the flashrom the led should blink constantly until the flashing process is completed.   

**The verify function is bugged right now, so if you get a verification error, simply switch the cart reader off and on again and manually verify the write process by reading the eprom to the sd card and using a hex editor on your PC to compare it against the source file.**