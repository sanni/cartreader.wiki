Since the Cart Reader does not need a PC to operate you can make it truly portable by adding a battery. 

#### Warning: Only use a high-quality battery with integrated protection circuit you bought from a reliable vendor. Check for short-circuits in your soldering work before inserting the battery. Never insert the battery into the holder the wrong way.      

#### 1) First you need to buy [this battery module](https://aliexpress.com/item/1005001829483872.html) and a matching 18650 battery. 

![image](https://dl.dropboxusercontent.com/s/40yb536lyb4mv8w/battery%20%280%29.jpg?dl=1)   

#### 2) Next connect the battery module to both the Arduino Mega and the Cart Reader shield.    

![image](https://dl.dropboxusercontent.com/s/zjter6hkuwjxvf9/bat_con.jpg?dl=1)  

Connect blue to blue, red to red, orange to orange and brown to brown.

![image](https://dl.dropboxusercontent.com/s/vm7flxl0bh0rx67/batteryconn.jpg?dl=1)  

#### 3a) If you want just the simple backplate print out these new parts [(1)](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/sidewall_battery.stl) [(2)](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/backplate_simple_battery.stl).   

![image](https://dl.dropboxusercontent.com/s/xvriulinbulb5wr/battery_back.jpg?dl=1)     
![image](https://dl.dropboxusercontent.com/s/2y6wbhdv7pe19eh/IMG_20180901_194335087.jpg?dl=1)  

#### 3b) If you want the full case print out these new parts [(1)](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/case_bottom_battery.stl) [(2)](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/case_top_battery.stl) [(3)](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/sidewall_battery.stl) [(4)x2](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/case_button_3mm.stl)

![image](https://dl.dropboxusercontent.com/s/0udh1gkl7kem90v/cartbatttop.jpg?dl=1)     
![image](https://dl.dropboxusercontent.com/s/krbkc3lecghsqbk/cartbattbot.jpg?dl=1)  

#### 4) In both cases you will also need these parts if you did not already print them earlier [(1)print with clear PLA](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/microsd_spacer.stl) [(2)](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/n64sleeve.stl) [(3)](https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/snes_spacer.stl)

#### 5) As soon as you plug in a microUSB cable into the Arduino's USB port the 18650 battery will be charged at 500mA. The battery module will automatically convert the 3.7V of the battery to 5V for use with the Cart Reader. The switch and the two USB ports on the battery module do not serve any purpose anymore. In this configuration there always has to be a battery inserted into the battery module or else the Arduino will not turn on. Sometimes if the Arduino does not turn on you have to plug a USB cable into the battery module and then turn the Cart Reader on.        