![image][single_cr]

# Parts list for building a single Cart Reader (HW Version 3)    
Total Cost: **~$50-$68** (depending on access to 3D printer)

## Electronic components:
- Download [**this excel file**][lcsc_spreadsheet] and upload it [**to lcsc.com**][lcsc_bom], then click on the blue add-to-cart button.<br /><br />
:information_source: **Note:** The **PIC12F629 microcontroller** from this spreadsheet needs to be [**flashed with the snesCIC**][flash_snescic] before soldering it to the Cart Reader PCB if you want to dump [**SA1 SNES games**][sa1_list].

Total: **$10** 

In case something is out of stock at LCSC you can have a look at the ["Parts list for building 10 Cart Readers"][ten_cr_anchor] below.

## Arduino modules:
- **Arduino Mega 2560(choose the cheaper standard version):** [aliexpress.com][arduino]
- **microSD Module:** [aliexpress.com][microSD]
- **0.96" 4 pin IIC OLED display** (*cart reader can work without a display using Serial Monitor too*): [aliexpress.com][oled]
- **SI5351A I2C Clock Generator** (*only needed for some special SNES carts*) [aliexpress.com][clk_gen]

Total: **$16**

## Cartridge slots:
- **GB/GBA Slot:** [aliexpress.com][gba_slot]
- **N64 Slot:** [aliexpress.com][n64_slot]
- **SNES Slot:** [aliexpress.com][snes_slot]
- **SEGA Mega Drive slot:** [aliexpress.com][md_slot]
- **N64 controller extension cable:** [aliexpress.com][n64_con_ext]

Total: **$18** (try to ask seller to combine shipping)

## Cart Reader PCB:
- Upload the file [cartreader.zip][cr_pcb] to a PCB manufacturer. Default settings are fine, just select the color you prefer.

Total: **$10.00** 

## 3D printed parts:
- Upload the [combined STL file][combined] to a 3D printer service like [Craftcloud3d][cc3d], select **mm** as units and **PLA** as material or print the [separate parts][case] yourself.<br /><br />
ℹ️ **Note:** the combined STL file includes the necessary 3D printed parts for the bare bones build. If you are interested in an enclosure, check out the [**Adding an enclosure**][enclosure] Add-on page in the Wiki.

Total: **$18.00** (or **$1.00** if you have a 3D printer)

## Screws:
- **8 (eight)** self-tapping M2x10 screws: [ebay.com][screws]
- **5 (five)** rubber feet: [ebay.com][feet]

Total: **$3.30**

## Misc items:
- **2 (Two**) wires (*~AWG24*) to solder the Arduino to the Cart Reader PCB (*JST battery connectors are another option*)
- A microSD card 

*You can leave out any part you don't need and the Cart Reader will still work since it's built fully modular. The only things you definitely need are the **Arduino Mega**, a **microSD card module** and **the slot for the cartridge** you want to dump or **the controller extension cable** in case of the N64 Controller Pak.*

## Add-ons and Adapters:
Be sure to check out the **Add-ons** pages in the Wiki.

*Please be aware that some consoles are only supported with the use of adapters.*

In order to read ROMs from all supported consoles, you will need to purchase parts (cartridge slots), as well as adapter PCBs. These lists should serve as a starting point for this build

### Consoles supported in this build:
- **Super Nintendo Entertainment System** (SNES)
- **Nintendo 64** (N64)
- **Game Boy** (DMG)
- **Game Boy Color** (GBC)
- **Game Boy Advance** (GBA)

### Other supported media
- **Nintendo 64 Controller Paks** *(Memory cards used for the games in the top list of [this link][n64_saves])*

### Consoles supported with the use of Adapters:
- **Nintendo Entertainment System** *(uses NES 72pin -> SNES 62pin adapter)*
- **Family Computer** *(uses Famicom 60pin -> SNES 62pin adapter)*
- **Sega Master System** *(uses SMS 50pin -> SMD/GEN 64pin adapter)*
- **WonderSwan** *(uses WS 48pin -> SNES 62pin adapter)*
- **Neo Geo Pocket** *(uses NGP 36pin -> SNES 46pin adapter)*

### Other supported media with the use of Adapters:
- **Flashrom chips** *(see complete list [here][repo_readme])*
- **Eprom chips** *(see complete list [here][repo_readme])*

---

![image][ten_cr]

<a name="ten_cr_anchor"></a>
# Parts list for building 10 Cart Readers
Total cost: **~$28** per unit

If you buy parts for 10 Cart Readers at once you only pay **~$280** which brings the price per unit down quite a bit thanks to economy of scale. This assumes that you have a 3D printer and a programmer for the PIC12F629 already. Prices may vary over time.

| Category | Name | # of parts included | # of parts needed per Reader | Order this many times | Total price | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Arduino     | Arduino Mega                  | 1   | 1 | 10x | $89.20 | [aliexpress.com][arduino]      |
| Arduino     | Clock Generator               | 1   | 1 | 10x | $34.05 | [aliexpress.com][clk_gen_10]   |
| Arduino     | micro SD Module               | 1   | 1 | 10x | $3.60  | [aliexpress.com][microSD]      |
| Arduino     | 0.96" 4-pin OLED              | 1   | 1 | 10x | $22.55 | [aliexpress.com][oled]         |
| Cart slot   | GBA cart slot                 | 10  | 1 | 1x  | $14.67 | [aliexpress.com][gba_slot_10]  |
| Cart slot   | MD cart slot                  | 10  | 1 | 1x  | $18.32 | [aliexpress.com][md_slot_10]   |
| Cart slot   | N64 Controller Extension      | 10  | 1 | 10x | $14.90 | [aliexpress.com][n64_con_ext]  |
| Cart slot   | N64 cart slot                 | 10  | 1 | 1x  | $16.86 | [aliexpress.com][n64_slot]     |
| Cart slot   | SNES cart slot                | 10  | 1 | 1x  | $20.03 | [aliexpress.com][snes_slot_10] |
| Case        | 3D Print                      | 1   | 1 | 10x | $6.00  | 130g PLA and 20h print time total for 10 sets.<br/>[...case/combined_no_tabs.stl][combined]|
| Case        | Rubber feet                   | 100 | 5 | 1x  | $1.34  | [ebay.com][feet]               |
| Case        | M2x10 screw                   | 20  | 8 | 4x  | $4.00  | [ebay.com][screws]             |
| Electronics | 100nF capacitor               | 100 | 1 | 1x  | $1.09  | [ebay.com][100nF_cap]          |
| Electronics | 10K resistor 0805             | 100 | 2 | 1x  | $0.99  | [ebay.com][10K_res]            |
| Electronics | 1K resistor 0805              | 100 | 1 | 1x  | $0.99  | [ebay.com][1K_res]             |
| Electronics | 1x40 male pinheader           | 15  | 3 | 2x  | $2.88  | [ebay.com][1x40_header]        |
| Electronics | 1x6 female pinheader          | 20  | 1 | 1x  | $1.45  | [ebay.com][1x6_header]         |
| Electronics | 1x7 female pinheader          | 10  | 1 | 1x  | $1.28  | [ebay.com][1x7_header]         |
| Electronics | 220R resistor                 | 100 | 3 | 1x  | $0.99  | [ebay.com][220R_res]           |
| Electronics | 22uF Tantalum 0805            | 10  | 1 | 1x  | $1.65  | [ebay.com][22uF_cap]           |
| Electronics | AMS1117 3.3V                  | 12  | 1 | 1x  | $0.99  | [ebay.com][AMS_117_reg]        |
| Electronics | 470uF capacitor               | 10  | 1 | 1x  | $1.83  | [ebay.com][470uF_cap]          |
| Electronics | PIC12F629(flash with snesCIC) | 10  | 1 | 1x  | $4.47  | [ebay.com][PIC_mc]             |
| Electronics | 5mm RGB LED Common Anode      | 10  | 1 | 1x  | $2.04  | [ebay.com][rgb_led]            |
| Electronics | SMD push button (4.3MM)       | 50  | 2 | 1x  | $1.87  | [aliexpress.com][smd_btn]      |
| Electronics | THT slide switch              | 50  | 5 | 1x  | $1.58  | [aliexpress.com][tht_sw]       |
| PCB         | Cart Reader PCB               | 10  | 1 | 1x  | $9.41  | [...pcb/cartreader.zip][cr_pcb] |

[discussion]:       <https://github.com/sanni/cartreader/discussions/58>
[single_cr]:        <https://dl.dropboxusercontent.com/s/gd748qjj1u6p8pz/blue.jpg?dl=1>
[lcsc_spreadsheet]: <https://www.dropbox.com/s/pzq9ccqypj1s9x5/LCSC_COM_BOM.xlsx?dl=1>
[lcsc_bom]:         <https://lcsc.com/user/bom>
[flash_snescic]:    <https://github.com/sanni/cartreader/wiki/Flashing-the-snesCIC>
[sa1_list]:         <https://en.wikipedia.org/wiki/List_of_Super_NES_enhancement_chips#List_of_Super_NES_games_that_use_enhancement_chips>

[clk_gen]:          <https://www.aliexpress.com/item/4000040035169.html>

[gba_slot]:         <https://www.aliexpress.com/item/4000290191316.html>
[n64_slot]:         <https://www.aliexpress.com/item/33002915153.html>
[snes_slot]:        <https://www.aliexpress.com/item/32914744213.html>
[md_slot]:          <https://www.aliexpress.com/item/32952082207.html>
[settings]:         <https://www.dropbox.com/s/06dnus50ikmsmya/pcb16.jpg?dl=0>
[combined]:         <https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case/combined.stl>
[cc3d]:             <https://www.craftcloud3d.com/>
[case]:             <https://github.com/sanni/cartreader/tree/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/case>
[screws]:          <https://www.ebay.com/itm/153446637938>
[feet]:            <https://www.ebay.com/itm/383913855124>


[enclosure]:        <https://github.com/sanni/cartreader/wiki/Adding-an-enclosure>
[guiformat]:        <https://web.archive.org/web/20200930150014/http://www.ridgecrop.demon.co.uk/guiformat.exe>

[n64_saves]:        <http://micro-64.com/database/gamesave.shtml>
[repo_readme]:      <https://github.com/sanni/cartreader/blob/master/README.md>

[ten_cr_anchor]:    <#ten_cr_anchor>
[ten_cr]:           <https://dl.dropboxusercontent.com/s/20f143p01krurjs/white.jpg?dl=1>

[arduino]:          <https://www.aliexpress.com/item/32850843888.html>
[clk_gen_10]:       <https://www.aliexpress.com/item/4000040035169.html>
[microSD]:          <https://www.aliexpress.com/item/1000001126725.html>
[oled]:             <https://www.aliexpress.com/item/4000699784061.html>
[gba_slot_10]:      <https://www.aliexpress.com/item/32679616019.html>
[md_slot_10]:       <https://www.aliexpress.com/item/32818505280.html>
[n64_con_ext]:      <https://www.aliexpress.com/item/4000211450286.html>
[n64_slot_10]:      <https://www.aliexpress.com/item/32840171489.html>
[snes_slot_10]:     <https://www.aliexpress.com/item/32628476315.html>
[feet_10]:          <https://www.ebay.com/itm/383913855124>
[screws_10]:        <https://www.ebay.com/itm/153446789295>
[100nF_cap]:        <https://www.ebay.com/itm/252743416585>
[10K_res]:          <https://www.ebay.com/itm/264322541209>
[1K_res]:           <https://www.ebay.com/itm/264322541209>
[1x40_header]:      <https://www.ebay.com/itm/261198030172>
[1x6_header]:       <https://www.ebay.com/itm/322909841013>
[1x7_header]:       <https://www.ebay.com/itm/401938483570>
[220R_res]:         <https://www.ebay.com/itm/191674303848>
[22uF_cap]:         <https://www.ebay.com/itm/302067970928>
[AMS_117_reg]:      <https://www.ebay.com/itm/194197374333>
[470uF_cap]:        <https://www.ebay.com/itm/252622023449>
[PIC_mc]:           <https://www.ebay.com/itm/251894930138>
[rgb_led]:          <https://www.ebay.com/itm/321479903205>
[smd_btn]:          <https://www.aliexpress.com/item/2024658734.html>
[tht_sw]:           <https://www.aliexpress.com/item/32827322833.html>
[cr_pcb]:           <https://github.com/sanni/cartreader/blob/bd3eaa106b6e4cbdffbfa89a3fb5fedf3e028b17/pcb/cartreader.zip>
   