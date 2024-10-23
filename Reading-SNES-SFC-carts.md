
![snes cart](https://github.com/user-attachments/assets/b2495b34-2a01-4493-99f5-53802e2e19cd)
![sfc cart](https://github.com/user-attachments/assets/2d5e3553-768a-4e53-af09-aa93e0398f05)

### Video of dumping a SNES cartridge   
[![SNES CARTRIDGE DUMPING](https://github.com/user-attachments/assets/50f485dd-c48e-4021-890e-6bd4b5ccec7e)](https://www.youtube.com/watch?v=SApt7RNwuzY)

### Setup   

Setup the switches like so:   

![](https://dl.dropboxusercontent.com/s/rj9rf0dcyzeespw/snes_jumper.jpg?dl=1) 
![5vhw5](https://github.com/user-attachments/assets/e77ef5f0-09d2-4142-8244-f9ff9e03c88b)
   

HW4/5 just needs to be switched to 5V.   
Then select Super Nintendo in the main menu and again Super Nintendo in the sub-menu. The game should now be automatically recognized and details about it should be shown on the screen.
If you're dumping a proto without valid header information you will get an error screen and then can set the mapping manually.   

### Notes on games with SA-1 and similar special chips:
To unlock cartridges with SA-1 you need both the Adafruit Clock Generator and the snesCIC installed.  
It's very important to provide the Nintendo Cart Reader with a high quality power source for dumping SA-1 games, not all USB ports will work. Best use a 5V/2A phone charger. An original iPhone or Amazon Fire Tab charger works great while a cheap Chinese phone charger might not unlock SA-1. 
You also will have to install a 470uF capacitor between VCC and GND to improve the Cart Readers supply power. Sometimes disabling the CLK1 switch will improve unlocking.    

Optionally you can calibrate the Clock Generator like explained [here](https://github.com/sanni/cartreader/wiki/Calibrating-the-ClockGen).

Most times it needs a second try to unlock the SA1 cartridge. Simply power cycle the SA1 chip by switching the cart reader off and on again.    

Since the SA1 chip locks part of the ROM away it is important to check the CRC32 of the SA1 ROMs after dumping. The Cart Reader only calculates the internal checksum which only verifies a small portion of the ROM.     
To calculate the CRC over the whole ROM you can use something like [Hashtab](http://implbits.com/products/hashtab/)
And compare the CRC to the one on the no-intro site.      

![](https://dl.dropboxusercontent.com/s/lztxhik81ifhsoz/hashtabcalc.jpg?dl=1)

![](https://dl.dropboxusercontent.com/s/4fyhv6yrnz6k1xq/datomatic.jpg?dl=1)



