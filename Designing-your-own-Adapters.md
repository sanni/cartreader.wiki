To design your own adapters you need to download and install the following software:    
- [KiCad 6](https://www.kicad.org/)   
- [FreeRouting V1.2.43](https://www.dropbox.com/s/6druq74xxnkz26p/FreeRouting1.jar?dl=1) (Source code and newer releases that might still be buggy can be found [here](https://github.com/freerouting/freerouting))   
- a Java Runtime Enviroment like [OpenJDK](https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.14.1%2B1/OpenJDK11U-jre_x64_windows_hotspot_11.0.14.1_1.msi)    

Making an adapter PCB will take you about three hours.    


### Important: This tutorial will not teach you how to use KiCad, you already need to know how Kicad works. It will just show you how I designed the adapters. To learn KiCad it's best to watch some Youtube videos about KiCad.


To start download and open the KiCad project of an already released adapter that fits your new adapter idea the best: https://github.com/sanni/cartreader/tree/master/hardware    
![image](https://dl.dropboxusercontent.com/s/4bzs925q2qxpz16/makepcb1.jpg?dl=1)   
 
Double-click on the kicad_pcb file    
![image](https://dl.dropboxusercontent.com/s/nqohls3i0i04nh3/makepcb2.jpg?dl=1)   

Select Global Deletion to get rid of all the traces    
![image](https://dl.dropboxusercontent.com/s/1zqggas3g9029yt/makepcb3.jpg?dl=1)   
![image](https://dl.dropboxusercontent.com/s/4gugt0xug60f80s/makepcb4.jpg?dl=1)   

Delete everything you don't need    
![image](https://dl.dropboxusercontent.com/s/ai58dzj2ysysouc/makepcb5.jpg?dl=1)  

Open the kicad_sch file     
![image](https://dl.dropboxusercontent.com/s/nabeg875c1wsdyw/makepcb6.jpg?dl=1) 

Delete everything you don't need       
![image](https://dl.dropboxusercontent.com/s/frgqty21h98c5sz/makepcb7.jpg?dl=1)   

Open the symbol editor    
![image](https://dl.dropboxusercontent.com/s/9ay3vmcji130tbh/makepcb8.jpg?dl=1)   

Right-click on the OSCR library and select new symbol   
![image](https://dl.dropboxusercontent.com/s/gv2wjvrjjnves2l/makepcb9.jpg?dl=1)   

Give the new symbol a name    
![image](https://dl.dropboxusercontent.com/s/fy3eqgur7y4ewqn/makepcb10.jpg?dl=1)   

If you want you can copy&paste from another symbol    
![image](https://dl.dropboxusercontent.com/s/rpysbbgwazzmopz/makepcb11.jpg?dl=1)   

Then you can rearrange everything until it matches the desired pinout and save    
![image](https://dl.dropboxusercontent.com/s/g36bc95gvf1wr7y/makepcb12.jpg?dl=1)   

Open the footprint editor    
![image](https://dl.dropboxusercontent.com/s/lclq4u5wjpjbqob/makepcb13.jpg?dl=1)   

Locate the OSCR library and create a new through-hole footprint    
![image](https://dl.dropboxusercontent.com/s/4cuhodtumbxsvd2/makepcb14.jpg?dl=1)  

Now place the needed pads, make sure you don't mix up the pin numbers compared to your symbol. You can choose a grid with the same spacing as the pin spacing of your cartridge slot to place the pads more quickly. Save once finished.       
![image](https://dl.dropboxusercontent.com/s/o0m6yti7hws1rwd/makepcb15.jpg?dl=1)   

Back in the schematics editor you can now place the newly created symbol    
![image](https://dl.dropboxusercontent.com/s/xxabqpket0s3hrx/makepcb16.jpg?dl=1)     
![image](https://dl.dropboxusercontent.com/s/pey02nx658lezyb/makepcb17.jpg?dl=1)   

Open your pinout next to the schematics editor. Now duplicate(Ctrl+D) the little flags next to the Cart Slot Top/Bottom Row pins one by one and move(m) and rotate(r) them to the right position on your newly added symbol.     
![image](https://dl.dropboxusercontent.com/s/kbjw8kcq4kf8847/makepcb18.jpg?dl=1)  

Once done you also need to connect either the +5V or +3.3V pin to the VCC pin according to the voltage your cartridge needs using the line tool to make the adapter compatible with HW4, HW5 ignores this and has its own voltage switch. Also make sure you give your symbol a reference name like U1.   
![image](https://dl.dropboxusercontent.com/s/p7x91mfakrw3paw/makepcb19.jpg?dl=1)   

Now perform an electrical rules check and fix all error that appear and save    
![image](https://dl.dropboxusercontent.com/s/l014vqjy5a283v8/makepcb20.jpg?dl=1)   
![image](https://dl.dropboxusercontent.com/s/blvxxnj6spg58ws/makepcb21.jpg?dl=1)   

Open the kicad_pcb file again and add your newly created footprint     
![image](https://dl.dropboxusercontent.com/s/pm29z1od6qcmptd/makepcb22.jpg?dl=1)   

Give it the same name as you have given the symbol in the schematic    
![image](https://dl.dropboxusercontent.com/s/mweohb4u1mta2t2/makepcb23.jpg?dl=1)   

Press the "Update PCB with changes made to schematic" button   
![image](https://dl.dropboxusercontent.com/s/ppv4g90lc0twf4e/makepcb24.jpg?dl=1)   

For the next step it is best if you align the grid to your solder pads. So choose same grid spacing as your pin spacing of your cartridge slot, then select a pad of your cartridge slot and press (m) then press (s) and left click. There should now be a little crosshair in the center of the pad and the grid should be aligned to the cartridge slot.    
![image](https://dl.dropboxusercontent.com/s/h4sc3kpp7fartri/makepcb25.jpg?dl=1)   

In the F.Silkscreen layer use the text tool to write the pinout next to each pin. This makes trouble shooting later easier. Once done save.  
![image](https://dl.dropboxusercontent.com/s/leo9n1ju3moc5gb/makepcb26.jpg?dl=1)  

Now select "Export" and "Specctra DSN"    
![image](https://dl.dropboxusercontent.com/s/2u35z0o03qsirem/makepcb27.jpg?dl=1)   

Launch FreeRouting and open the dsn file that you just exported    
![image](https://dl.dropboxusercontent.com/s/cz5il8gr9n8uzim/makepcb28.jpg?dl=1)   

Click "Autorouter" and wait a little    
![image](https://dl.dropboxusercontent.com/s/eg05ff2h2nrstxc/makepcb29.jpg?dl=1)   

Once the routing is done the batch optimization will start which can take quite some time    
![image](https://dl.dropboxusercontent.com/s/dz3o9rn2b6ximm0/makepcb30.jpg?dl=1)   

As soon as it has finished you can select "Export Specctra Session File"   
![image](https://dl.dropboxusercontent.com/s/2k877eg2ytdcrrd/makepcb31.jpg?dl=1)   

Import the session file in KiCad    
![image](https://dl.dropboxusercontent.com/s/y4xcdn5ivucmg27/makepcb32.jpg?dl=1)   

Press "Show the design rules checker window" to fix any issues. This step is super important, especially after using the autorouter. After that open the 3D viewer to check if the silkscreen looks ok too    
![image](https://dl.dropboxusercontent.com/s/2259kt6bcqujfko/makepcb33.jpg?dl=1)  
![image](https://dl.dropboxusercontent.com/s/syjmismtqoic29b/makepcb34.jpg?dl=1)   

Finally select "Plot"   
![image](https://dl.dropboxusercontent.com/s/gtmap8sh106r3ss/makepcb35.jpg?dl=1)   

Press the "Plot" button and the "Generate Drill Files" button   
![image](https://dl.dropboxusercontent.com/s/nc7wbfsgl3cibcx/makepcb36.jpg?dl=1)   

 Press the "Generate Drill File" and "Generate Map File" buttons     
![image](https://dl.dropboxusercontent.com/s/5ocjc0gf2o7u3cu/makepcb37.jpg?dl=1)  

Finally put all the Gerber files into a zip and upload it to a PCB maker
![image](https://dl.dropboxusercontent.com/s/lfp8aslu5ydmx8y/makepcb38.jpg?dl=1)     