This was the very first hardware version. It only had a SNES cartridge slot.    

![image](https://dl.dropboxusercontent.com/s/p0efo94pqqzbjc3/v6_3dmodel.gif?dl=1)     

#### Updating the firmware:
The latest Arduino sketch should still be compatible as long as you do the following code change in Cart_Reader.ino before uploading.   

```
/******************************************
   Define Input
******************************************/
// If you are using the old version with only one button add // in front of the next line
//#define enable_Button2
```

### More information:    
[[Cart Reader V1 PCB Build Guide]]     
[[Cart Reader V1 User guide]]    