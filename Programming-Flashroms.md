The OSCR can also program single flashroms. Supported are the same flashroms as with SNES repros since the "Flashrom Programmer" and SNES "Flash repro" menus share the same code in flash.ino.

Currently there is no flash adapter PCB for HW5 but you can modify the HW3 adapter:
- cut the trace going to SNES CPU Clock and rewire Flashrom OE to SNES CS
- cut the trace going to SNES IRQ and rewire Flashrom WE to SNES WR

![233331256-3df5bf89-e27d-459d-a9a0-66ffc0c9d6cc](https://user-images.githubusercontent.com/19169494/233434145-4053a92e-4654-4ac5-99b0-693b01b133bd.jpg)
![233331265-7cd45f8b-efcd-4b0a-b958-19cb031c29db](https://user-images.githubusercontent.com/19169494/233434152-7b45b8d3-91d7-487a-8956-3b54ed19d108.JPG)

This flash adapter PCB uses the SOP44 and TSOP48 adapters from a TL866 programmer and has two switches to change the pinout of the SOP44 between 29L3211 and 29LV160.   

![233331268-2515b94e-36c3-434f-a24f-5d3a1feef74c](https://user-images.githubusercontent.com/19169494/233434156-d4172022-2363-4b13-8a3e-62b0a52e1d9e.JPG)
