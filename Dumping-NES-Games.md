### Video of dumping a NES cartridge   

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YJopO5ZfGww/0.jpg)](https://www.youtube.com/watch?v=YJopO5ZfGww)   

### Supported cartridges   

Here is the list of the currently [supported mappers](https://github.com/sanni/cartreader/blob/master/Cart_Reader/NES.ino#L28).
The mapper is the first number in each line. 
To know what mapper a cartridge uses you can check this [database](http://nes.dnsabr.com/)

### Setup   

Switch settings:   
![](https://dl.dropboxusercontent.com/s/5np6jvcv7x6ilvl/flash_jumper.jpg?dl=1)
![5vhw5](https://github.com/user-attachments/assets/0754872e-8367-4921-a2b4-784df682719e)
     

The mapper and size gets selected automatically but that currently doesn't work for all games.
So you might have to browse through the included database.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/C7_v41MZW6c/0.jpg)](https://www.youtube.com/watch?v=C7_v41MZW6c)     

You can enable fast scrolling when you press and hold the rotary encoder button until the LED lights up. It scrolls 30 entries at once, to deactivate hold the button pressed until the LED lights up again.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/ihO57j_eyWU/0.jpg)](https://www.youtube.com/watch?v=ihO57j_eyWU)      

### Database    

The database is still a work-in-progress. If you have a game that does not get automatically detected you can check the dump log and compare the first bank/last bank CRC32s that the OSCR reads out of the cartridge with the second CRC32 listed in nes.txt.     

In this example the OSCR calculated 4AD01697 and 433706F0 for Super Mario Bros.     

![wgfafsadffafafff](https://user-images.githubusercontent.com/19169494/218257084-35d76fac-3408-4637-b0b9-c686f588a950.jpg)   

And the nes.txt database has 4AD01697, so the game gets recognized correctly. Note: It will most likely not detect the exact region or revision, that's normal.    

````
Super Jeopardy! (USA).nes
CF4487A2,9B25F249,4E45531A081010080000000000000002

Super Mario Bros. (Europe).nes
9A2DB086,4AD01697,4E45531A020101080000000001000001

Super Mario Bros. (World).nes
D445F698,2F5CD53A,4E45531A020101080000000002000001

Super Mario Bros. + Duck Hunt (Europe).nes
91B4B1D7,300619D4,4E45531A04022148000000000100002A
````

### Manual mapper setup    

If you can't find the game in the database at all you can also manually select the mapper and size information of the cartridge.     
You can find the needed info on one of those websites, it's important that you input all the info correctly and don't leave anything out.      
- http://nes.dnsabr.com/
- http://bootgod.dyndns.org:7777  
- https://nescartdb.com/    
- http://tuxnes.sourceforge.net/nesmapper.txt     

![nesdumpset](https://user-images.githubusercontent.com/19169494/133679871-14f6dfa0-d475-4cb4-832a-d503cdd55ce1.jpg)    

The Cart Reader can output both a *.bin and *.nes file. The *.bin file contains just the maskrom data of the cartridge while the *.nes file has an addition iNES emulation header added. This header is not found in the cartridge. The Cart Reader has a database with all the emulation headers and tries to add the header to the bin file after dumping but it might not recognize all the games.     

To manually add the emulation header you can go to http://nes.dnsabr.com and search for your game. Once found copy the 32 letters/numbers from the Header (hex) column and paste them in front of the data in the nes bin file using a hex editor. It is important that you don't overwrite any of the existing bytes but add it in front.     

![emuheader0](https://user-images.githubusercontent.com/19169494/158785881-758cef89-49e6-4e77-be5d-d41ffe2d9e3a.jpg)    

![emuheader1](https://user-images.githubusercontent.com/19169494/158785599-8be636a6-325e-4a52-b284-c011568fb857.jpg)    

