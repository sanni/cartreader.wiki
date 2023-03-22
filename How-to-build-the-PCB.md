#### -1) Start by flashing the latest Cart Reader code to the Arduino like [shown here.](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino)    

#### 0) Next watch this video   
[![](https://dl.dropboxusercontent.com/s/1ivtzp2swtemqn6/buildytprev.jpg?dl=1)](https://www.youtube.com/watch?v=EgYQeU0MP-U)

#### 1) Now desolder the transistor and the 5V voltage regulator from the Arduino board. Don't skip this step, it's important.   
These two parts need to be removed so that the Cart Reader can switch the Arduino between 5V and 3.3V. On the Robotdyn Arduino the transistor is located a little bit further to the right just below the CH340 chip, like shown in the video. For the official Arduino Mega follow this picture.    
    
![image](https://dl.dropboxusercontent.com/s/38ad01xbej3k1rx/0.png?dl=1)   

#### 2) Solder SMD parts.     
Be careful the 22uF tantalum capacitor(positive side is marked with a line and faces the 22uF marking on the PCB) and the PIC microcontroller(the dot on the chip lines up with the notch on PCB) have to be soldered in a certain orientation. The PIC also has to be [flashed with the snesCIC code](https://github.com/sanni/cartreader/wiki/Flashing-the-snesCIC) before you solder it to the PCB. The AMS1117-3.3 voltage regulator here needs to be 3.3V so you can't re-use the 5.0V one you de-soldered earlier. The 100nF capacitor and the resistors are not polarized and can be soldered in any orientation.    
![image](https://dl.dropboxusercontent.com/s/g3qb3azseqfexck/2.png?dl=1)   

#### 3) Solder the GBA slot, the switches, the male pin-headers and the female pin-headers for the clock generator and for the mSD and/or full-size SD module.    
![image](https://dl.dropboxusercontent.com/s/yl97fuhrrlc6qup/3.png?dl=1)   

#### 4) Place the SNES spacer underneath the SNES slot and solder it together with the Mega Drive slot and N64 slot. Next solder the two pushbuttons.     
The SNES spacer raises the SNES slot a little so that you don't have to trim the pins of the SNES slot, but it's optional.
Be careful not to short the pins of the buttons to the metal casing, which can easily happen if you use too much solder.    
![image](https://dl.dropboxusercontent.com/s/jkxocrokzlb6l33/4.png?dl=1)   

#### 5) Solder OLED and configure the two OLED solder jumpers depending on whether [pin 1 of the OLED is GND or VCC.](https://dl.dropboxusercontent.com/s/1lpkaau5pjib50o/oledtype.jpg?dl=0)    
![image](https://dl.dropboxusercontent.com/s/upuiektapg3g9vo/5.png?dl=1)   
![image](https://dl.dropboxusercontent.com/s/mftvmhs1y0o9hxg/oledconfig.jpg?dl=1)   

#### 6) Install the SD spacer using some double-sided sticky tape or hot glue and solder the legs of the LED as shown, be careful not to short anything.     
Red, green and blue are negative pins. The longer leg of the LED is positive. The positive pin is marked on the PCB with a circle around the hole.      
![image](https://dl.dropboxusercontent.com/s/d7zlxckfm56xcf7/6.png?dl=1)   

#### 7) Solder N64 controller plug.    
![image](https://dl.dropboxusercontent.com/s/vcujne7fzmb6r2v/7.png?dl=1)   

#### 8) Install the Adafruit Clock Generator and the SD module.    
You have to either desolder or bend and trim the pins of the microSD module before plugging it into the 6-pin connector.    
Be sure to solder the pin header to the Clock Generator the right way, the 0, 1, 2 etc. markings on the clock gen PCB need to align with the CLK0, CLK1, CLK2 print on the Cart Reader PCB.     

![image](https://dl.dropboxusercontent.com/s/tmwdzsetac0hwb1/sdpinv17.jpg?dl=1)   

![image](https://dl.dropboxusercontent.com/s/ehbay8k0ff79gdu/82.png?dl=1)   

#### 9) Solder two wires to connect the Arduino to the Cart Reader shield.    
Because we de-soldered the two parts from the Arduino earlier we now need to create a new path for the supply voltage. Connect a wire from the GND pad of the Cart Reader shield to any GND point on the Arduino board and a second wire from the 5V pad to the point right after the green fuse.    
In the video I add a 47uF capacitor here but a bigger 470uF soldered sideways is strongly recommended for SNES SA-1 carts. You can desolder the barrel plug connector if you need more space for the capacitor.  
![image](https://dl.dropboxusercontent.com/s/7p3ienmtzifvnny/9.png?dl=1)   

#### 10) Plug-in the Arduino.   
![image](https://dl.dropboxusercontent.com/s/8hotst37hquqsnm/10.png?dl=1)   

#### 11) Screw the backplate and sidewall in place.   
![image](https://dl.dropboxusercontent.com/s/ogh7aae9hc8vi0l/11.png?dl=1)   

#### 12) Add the N64 slot sleeve.   
![image](https://dl.dropboxusercontent.com/s/ah4w1rtmmvp3avv/12.png?dl=1)   

#### 13) Picture of a soldered Cart Reader PCB (22uF tantalum cap was replaced by 47uF electrolytic since I didn't have the tantalum at hand and a 470uF cap was added between 5V and GND to improve SA-1 compatibility).     
![image](https://dl.dropboxusercontent.com/s/n6nwd7qkodnojwd/builtpcb.jpg?dl=1)   
