The OSCR mostly uses off-the-shelf modules and a few custom designed PCBs. Here you will find links to everything you need to buy in order to build an Open Source Cartridge Reader yourself. If you're not comfortable with buying from Aliexpress you will also find a list of local vendors that offer part kits.   

![image](https://dl.dropboxusercontent.com/s/prw0tqas7rm1spf/hw5_options.jpg?dl=1)   

# List of sellers offering DIY part kits    
- [Bonzo's Retro Shop](https://bonzosretro.shop/products/sanni-cart-reader-v5)    
- [StarshadeRETRO](https://store.starshade.dev/product/oscr-hw5-complete-kit-diy)
- [DavisStoreMx](https://www.tindie.com/products/devdavisnunez/sanni-open-source-cartridge-reader-oscr-hw5-rev5/)
 
Note: This list only contains links to part kits and not prebuilt cart readers. Its intention is to lower the barriers to entry for (first time) DIYers. The sellers are not vetted so always use caution and common sense when buying online, especially since this is a public wiki and everyone can add new links.

# Parts list sourced from Aliexpress/JLCPCB   
Expected parts price for one unit     
[Picture of Aliexpress order](https://www.dropbox.com/s/63pptoy2fv9ahbl/aliexpress_order.png?dl=1) $94 incl. 19% Tax and Shipping      
[Picture of JLCPCB order](https://www.dropbox.com/s/dft06rmy16fq73s/jlcpcb_order.jpg?dl=1) $22 for PCBs, $17 for 3d printed frame = $40 incl. 19% Tax and Shipping      
**Total:** $134

> [!IMPORTANT]
> If you live in the USA and are ordering parts from China, the unpredictability of the tariff situation could result in you paying far more in fees than the total cost of the parts you are ordering. In some cases, this can be by an order of magnitude or more (a $1 part could end up costing you $40 in fees in some circumstances).
>
> Because this is an evolving issue, it is not reasonable to keep this page up-to-date with accurate advice on purchasing parts from China, especially since the situation could change at any time and retroactively affect orders that are still in transit.
> 
> Personally, I think the best thing to do for those based in the US is to try to wait out this tariff situation. If you can't wait and must order now for some reason, then purchasing from a US-based seller that has kits or pre-builts _**in stock**_ is probably the best move. -[Remy](https://github.com/Ancyker)

# Another parts list.  The sources change, but this is a list of parts, quantity, and location
[PDF of worksheet](https://drive.google.com/file/d/1aRVhRejVZq-u3eFZhQLZJKLe_S9c8d1c/view?usp=sharing) 

# Warning     
There is a new Mega 2560 Pro PCB design that does not work with 3.3V anymore. The Cart Reader only turns on at the 5V switch setting. Therefore it is advised to buy a Mega Pro with the old PCB design.
      
![image](https://dl.dropboxusercontent.com/s/k553fda1etez7jh/goodvsbad.jpg?dl=1)   

Specifically you are searching for a Mega 2560 Pro that looks like this:   

![mega2560](https://user-images.githubusercontent.com/19169494/233834795-fcce813f-6512-4e54-9070-06cbb5aabd6b.jpg)

Background: The Cart Reader under-volts the Atmega2560 to 3.3V when dumping GBA/N64 to achieve the proper voltage levels on all data and address pins.  

# PCBs:    
- Download [main_pcb_hw5_gerber.zip](https://github.com/sanni/cartreader/blob/master/hardware/main_pcb_hw5/main_pcb_hw5_gerber.zip) and either the [six_slot_adapter_gerber.zip](https://github.com/sanni/cartreader/blob/master/hardware/six_slot_adapter/six_slot_adapter_gerber.zip) for the 7-slot build or [any single adapter PCB](https://github.com/sanni/cartreader/tree/master/hardware) for the 2-slot build like the [n64_adapter_gerber.zip](https://github.com/sanni/cartreader/blob/master/hardware/n64_adapter/n64_adapter_gerber.zip) and upload them to a [PCB maker](https://github.com/sanni/cartreader/wiki/How-to-order-a-PCB)
- You don't have to change any of the settings but you can select a color you like.   
- If you want to dump SNES SA1 carts you will also need the [PIC_adapter PCB](https://github.com/sanni/cartreader/wiki/What-to-order#snescic-optional-for-dumping-snes-carts-with-sa1-chip)

For those in the USA, you can order a PCB kit from [StarshadeRETRO](https://store.starshade.dev/product/oscr-hw5-pcb-kit) which contains all 3 PCBs.

# 3D print:
- Either print the more simple [Main PCB stand](https://github.com/sanni/cartreader/blob/master/hardware/main_pcb_hw5/Main%20PCB%20Stand%20-%20Right%20N64%20Adapter.stl) or this [Fully Enclosed Shell](https://www.printables.com/model/409926-kytor-industries-fully-enclosed-open-source-cartri)    
(use FDM printer with PLA, SLA resin doesn't work that good with the heat-set inserts)    

# Modules:    
- Mega 2560 Pro [Aliexpress](https://www.aliexpress.com/w/wholesale-Mega-2560-Pro.html) [Amazon](https://www.amazon.com/s?k=mega+2560+pro) [Reichelt](https://www.reichelt.de/at/de/arduino-kompatibles-mega-2560-pro-board-ard-mega2560-pro-p299355.html?&nbc=1)            
- MKS MINI12864 V3 LCD https://www.aliexpress.com/item/1005002998072234.html     
- SI5351 clock generator https://www.aliexpress.com/item/1005005973846876.html or https://www.adafruit.com/product/2045 (the Adafruit one seem to always work, the ones from Aliexpress have been reported to make problems sometimes, the clock generator is only needed for N64/SNES/NP/SV)
  - Instead, you could order the RTC + Clock Generator combo module. It combines the features of the clock generator with a real-time clock and is available from [StarshadeRETRO](https://store.starshade.dev/product/rtc-clkgen-module) (USA) and [Save the Hero Builders](https://savethehero.builders/products/rtc-real-time-clock-generator) (Japan). It installs in place of the standard clock generator.

# Female pin headers:     
- two 1x3  
- one 1x7    
- one 1x8 
- two 1x16     
- two 1x21    
- one 1x36    
- one 1x38    

Here you can buy some of them: https://www.aliexpress.com/item/4001198421663.html       
For the rest you need to buy 1x40 2.54mm female headers and then cut them down to size: https://www.aliexpress.com/item/4000873858801.html (this listing also includes the male headers for the CIC adapter)     
     
# Male pin headers:     
- two 1x40 2.54mm 19mm long(total length) https://www.aliexpress.com/item/1005007079125109.html    
- one 1x8 2.54mm 11mm long(= standard size, for CIC adapter PCB, included in the link for the 1x40 2.54mm female headers above) 

# LCD connector (EXP1, EXP2 on PCB)   
- two 2x5 2.54mm IDC male box header https://www.aliexpress.com/item/1005001400147026.html   
- two 2x5 2.54mm IDC female ribbon connectors https://www.aliexpress.com/item/32852909764.html   
     
# Cartridge Slots
| Pitch  | Pins | System(s)          | Links
| :----: | :--: | ------------------ | -----
|  2.5mm | 72   | NES                | [Aliexpress](https://www.aliexpress.com/item/32865905959.html)<br>[Aliexpress (USA)](https://www.aliexpress.us/item/3256805742761585.html)
| 2.54mm | 60   | Famicom            | [Aliexpress](https://www.aliexpress.com/item/1005006078614272.html) (2x30, straight)<br>[Aliexpress (USA)](https://www.aliexpress.us/item/3256805938277896.html?pdp_ext_f=%7B%22sku_id%22:%2212000035863753413%22%7D)<br>[DigiKey](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/5530843-7/770546)
|  2.5mm | 62   | SNES/SFC           | [Aliexpress](https://www.aliexpress.com/item/1005004030923724.html)<br>[Aliexpress (USA)](https://www.aliexpress.us/item/3256805938277896.html?pdp_ext_f=%7B%22sku_id%22:%2212000035863753416%22%7D)
|  2.5mm | 50   | N64                | [Aliexpress](https://www.aliexpress.com/item/1005004032161155.html)<br>[Aliexpress (USA)](https://www.aliexpress.us/item/3256805938277896.html?pdp_ext_f=%7B%22sku_id%22:%2212000035863753412%22%7D)
| 2.54mm | 64   | Mega Drive/Genesis | [Aliexpress](https://www.aliexpress.com/item/1005001884522039.html) (2x32, straight)<br>[Aliexpress (USA)](https://www.aliexpress.us/item/3256805938277896.html?pdp_ext_f=%7B%22sku_id%22:%2212000035863753414%22%7D)<br>[DigiKey](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1761469-1/2688514)
| 2.54mm | 50   | Master System      | [Aliexpress](https://www.aliexpress.com/item/1005006078614272.html) (2x25, straight)<br>[Aliexpress (USA)](https://www.aliexpress.us/item/3256805892299520.html?pdp_ext_f=%7B%22sku_id%22:%2212000035632059833%22%7D)<br>[DigiKey](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/5530843-5/770544)
|  1.5mm | 32   | GB(C)/GBA          | [Aliexpress](https://www.aliexpress.com/item/4000290191316.html)<br>[Aliexpress (USA)](https://www.aliexpress.us/item/3256806171638046.html)

For those in the USA, you can order a slot kit from [StarshadeRETRO](https://store.starshade.dev/product/oscr-hw5-slot-kit), which contains all of the needed slots.

> [!IMPORTANT]
> When ordering the N64 slot, be aware that some sellers on Aliexpress may send you a slot with a 2.54mm pitch. This can cause shorting of cartridge pins when attempting to dump N64 cartridges.
> 
> For the NES slots, note that the slots are of questionable quality with too much grip.

# Screws:  
- 18mm or 19mm long M2 female-female spacers, 3mm in diameter https://www.aliexpress.com/item/4001271908929.html     
(Note: The gap between the two PCBs is ~18.5mm, with the 18mm spacers you will have to add one of the 1mm plastic washers to each spacer)
- 10mm long M2 screws https://www.aliexpress.com/item/32971605141.html    
- 6mm long M2 screws https://www.aliexpress.com/item/32971605141.html   
- 1mm thick M2 plastic washers https://www.aliexpress.com/item/33021883302.html     
- 3mm thick M2 brass inserts https://www.aliexpress.com/item/4000585933306.html     
     
# Misc:
- N64 controller connector https://www.aliexpress.com/item/32844070827.html     
- two slide switches https://www.aliexpress.com/item/4000218053209.html    
- SD card (either FAT32 or exFAT formatted)     
- one 3mm LED (through hole, max 20mA) https://www.aliexpress.com/item/1005003432647675.html   
- one 1K Ohm resistor (through hole, metal film, 1/4W) for N64 Controller https://www.aliexpress.com/item/1005002670881002.html    
- one 220 Ohm resistor (through hole, metal film, 1/4W) for the LED https://www.aliexpress.com/item/1005002670881002.html   
- one 470uF capacitor (through hole, 10V or 16V) https://www.aliexpress.com/item/1005006814611985.html
- silicone rubber feet (8mm) https://www.aliexpress.com/item/32514500567.html     
- one male-to-female dupont wire (length doesn't matter, instead of the dupont wire you can also use any other wire, it does not have to be detachable) https://www.aliexpress.com/item/4000812552635.html    

# snesCIC (optional for dumping SNES carts with SA1 chip):     
- [PIC_adapter_gerber.zip](https://github.com/sanni/cartreader/blob/master/hardware/cic_adapter/PIC_adapter_gerber.zip) PCB (just upload the zip to jlcpcb.com)
- MICROCHIP PIC12F629-I/P flashed with [snescic-lock-resync.hex](https://github.com/mrehkopf/sd2snes/tree/develop/cic) https://www.buyicnow.com/it.php?i=114 (DIP version, easier to solder, order [EEprom programming service](https://www.buyicnow.com/ser.php?i=2) too and send them the hex file via eMail so they can flash it for you) https://www.aliexpress.us/item/3256804860792483.html 
- 100nF ceramic capacitor (through hole, 5mm hole spacing, 50V) https://www.aliexpress.com/item/1005003480051494.html   
- PIC programmer (optional, if you don't order from buyicnow with the programming service, see [here](https://github.com/sanni/cartreader/wiki/Flashing-the-snesCIC) for details)

For those in the USA, you can order a pre-built and pre-programmed CIC module from [StarshadeRETRO](https://store.starshade.dev/product/oscr-hw5-cic-smt), which has already been tested on an OSCR against an SA1 cartridge.

# RTC: Real-Time Clock (Optional)
If you want the modified/created times on the SD card to be the real times, you'll need to install the RTC. See the full write-up on [[Real‐Time Clock]] for more details.

You can order the RTC + Clock Generator combo module to add RTC to any OSCR build with the ClockGen header. It is available from [StarshadeRETRO](https://store.starshade.dev/product/rtc-clkgen-module) (USA) and [Save the Hero Builders](https://savethehero.builders/products/rtc-real-time-clock-generator) (Japan).

You can also purchase a [PCB Kit from StarshadeRETRO](https://store.starshade.dev/product/oscr-and-accessories/oscr-hardware/oscr-hw5-pcb-kit) and select to have the components preassembled on it.

# Vselect: Automatic Voltage Selection (Optional)
Allow the firmware to change the voltage for you. See the full write-up on [[Automatic Voltage Selection]] for more details.

For those in the USA, you can order a pre-built Vselect module from [StarshadeRETRO](https://store.starshade.dev/product/oscr-and-accessories/oscr-accessories/oscr-hw5-vselect). The module can be used for new HW5 builds or older ones without the option. You can also purchase a [PCB Kit from StarshadeRETRO](https://store.starshade.dev/product/oscr-and-accessories/oscr-hardware/oscr-hw5-pcb-kit) and select to have the components preassembled on it.

# Power Bank (optional):   
To use the Cart Reader on the go you can connect it to a power bank. But it is important that the power banks supports low current devices without shutting off. 

For example it could say something like this "Even Wider Compatibility Unlike the market’s most power banks incapable of charging low-current accessories, INIU portable charger can work with not only all the phones, tablets but your smaller devices like AirPods, Bluetooth headphones, fitness trackers, smart watches, etc."    
Source: https://www.amazon.com/INIU-High-Speed-Flashlight-Powerbank-Compatible/dp/B07CZDXDG8   