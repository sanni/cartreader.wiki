The automatic mapper configuration works by calculating two CRC32 checksums over 512 byte of data each found in the PRG ROM of the NES cartridge.    
The first at offset 0x8000 and the second at 0xE000 as seen by the Cart Reader with no mapper selected. The Cart Reader calculates checksums of two areas because by default some games have the first bank and some games have the last bank mapped while the other is just random data.
The OSCR then compares these checksums to the second number in the nes.txt database:

nes.txt
````
game.nes
91547086,4A776974,4E45555A020101080000000001000001
````
(So in this case 4A776974)

In the log you see the two calculated checksums(from 0x8000 and 0xE000) the Cart Reader searches for in nes.txt.

````
[+] NES/Famicom

Searching database
for 584E57A6 or 18843011...

CRC not found in database
Using manual selection
````

In case it doesn't find them in nes.txt it then also prints those 512 bytes of the ROM at addresses 0x8000 and 0xE000 for manual inspection.
````
Printing PRG at 0x8000
f0 f0 b0 f0 3c 3c 3c 3c 3c 3c f0 f0 fc c0 33 0f
3c f0 c0 0f fc c0 0f f3 0f fc 30 3f c3 2f cc cf
83 3f 0c ff 0f fc 03 cf ef 0f fc 00 cf ff 0f f0
00 83 3f 0f f0 c0 e3 f3 00 0f 3c 3f 03 0f cc cf
c0 c3 fb 00 0f cc 03 0f f3 c0 03 0f 3c f0 f0 c0
c0 c3 c3 c3 c3 c3 c3 c3 f0 f0 b0 3c 3c 0f 0f c3
c3 f0 3c 0c cf c3 f0 3c 0c cb c3 f0 3c 3c 0f cb
c3 c3 f0 30 3c 3c 3c 0c 0f 0f 0f 0f 0f 0f 3c 3c
fc f0 c0 0b 0f fc cc 03 3f fc 03 fc 30 3f c0 0f
cf 0f f0 0f cf cf c0 3f f0 fc 3c f0 0f 3c ff 3c
e0 0f 3c fc 3c c0 0f 3c ff 3c f0 00 c3 cf c0 0f
cc cf c0 03 f3 00 3c cc 0f f8 c0 0f 3c f0 03 0f
2f 3c f0 f0 c0 c0 c3 c3 c3 c3 c3 c3 c3 f0 f0 f0
3c 3c 0c 0f cf c3 f3 30 3c cf c3 b0 3c 0f c3 f2
b0 3c 3c 0f 0f c3 c3 c3 c3 f0 f0 f0 f0 f0 f0 f0
f0 c0 c3 03 0f 3f fc f0 03 0f fc c0 0f fc 00 3f
cc 0f f0 0f f3 33 fc 03 f3 f3 c0 2f 3c ff 0c f0
03 3c ff 3f f0 03 3c ff 3c f0 0b 3c 3f 0f fc c0
f3 33 c0 03 c3 03 f0 c3 fc 00 3f cc 0f 3c c0 03
3c f0 c0 03 0f 3c 3c f0 f0 f0 f2 f0 f0 f0 f0 f0
f0 f0 3c 3c 0c 0f 0f cb c3 f2 30 0c cf c3 70 3c
0f c3 f3 30 3c 0c 0f cf c3 c3 f3 f0 f0 f0 30 fc
3c 3c f0 f0 f0 f0 c2 c3 0b 0f 3c f0 c0 0f fc e0
cf fc 80 3f cc 0f f0 03 f3 33 f0 03 f3 cf c0 3f
30 ff 3c f0 0f 3c ff 3c f0 0f 30 fc 3c c0 0f 3c
ff 0c fc 00 f3 03 e0 0b e3 03 f0 03 fc 00 3f cc
0f fc c0 0f 3c f0 c0 0f 0f bc 3c f0 f0 f0 c2 c3
c3 c3 c3 c3 c3 f3 f0 f0 30 3c 3c 3c 0f cf c3 30
3c cf c3 b0 0c cf f3 f0 30 3c 3c 2c 0f 0f 0f c3
cb c3 c3 c3 c3 c3 0b 0f 0f 0f 3c fc f0 c2 03 3f
f0 c0 2f fc 00 3f f0 03 fc c3 fc 00 ff 00 fc 00
ff 03 f3 cf c0 3f f0 fc 33 c0 3f c0 fc f3 c0 3f

Printing PRG at 0xE000
ff 07 80 5f 27 0b a0 e7 8e eb 03 f0 13 07 f4 ff
87 70 0c 38 50 02 f8 ff ff 00 a0 ff 3f 00 e0 f8
f1 eb f8 38 00 c0 ff 43 05 c0 ff ff 09 a2 03 27
a0 c0 ff ff 1f 80 ad 2a 80 ff ff 01 00 04 f0 ff
ff 7f 00 00 ff 13 c0 ff 02 f8 01 a8 ff a9 1f fd
01 00 c0 ab ff ff 0f 00 00 fe bf 00 a0 17 f8 ff
a3 3a 01 00 e0 ff ff ff 07 00 00 00 fc ff 0f fd
27 80 ff 07 00 f0 1f 7e 00 c4 ff ff ff 21 00 00
00 e0 ff ff ff fb da 01 00 00 00 ff ff 1f f8 01
00 c0 ff ff 5f 45 00 58 09 00 f8 4f fe ff 4f fc
07 00 00 00 f6 ff ff ff 03 c0 01 a0 fd af e2 2b
80 bf 00 b0 1f bf f0 03 00 fe ff 3f 00 00 f8 ff
1d 00 f0 ff ff 0b 00 c0 7f 00 f8 00 fd ff 0f e0
ff 01 00 c0 ff ff 42 05 ec 00 fe 1f 00 fe fd 1f
fe 8b 04 00 e0 3f 00 fc ff 0f 00 c7 ff f7 3f 00
00 d4 ff 1f 3d 00 fc 07 00 80 ff 77 00 f8 cf 02
c7 a6 ff ff 0b 1c c0 c1 1f 00 f0 bf 38 a0 ff 1f
00 e0 3f 00 00 ff d1 ff ff 09 00 f8 7f e1 07 08
00 f8 7f e0 3f 7e 02 f8 0f 00 e8 ff ff 3f 00 00
ff 01 40 ff ff 03 00 80 ff ff 2f 00 f8 7f 02 00
f0 f3 c7 ff 77 00 00 e0 ff 5f a0 ff 07 a0 3f 00
00 ff 7f e1 00 f0 ff 1f 00 00 e8 7f 68 fb ff 03
50 09 80 d4 bf 4e fd 3e e8 9f 08 ec 27 00 00 fb
ff ff 07 00 00 3f 81 1f c0 ff ff 2f 0a 00 00 f0
e3 ff ff 17 00 00 fc a5 84 5d c0 ff ff 07 00 5c
c0 ff 1f ff 01 00 f8 ff ff 00 00 00 ff ff ab ff
0f 00 02 20 00 ff f7 7f 00 80 7e ff 0f e8 3f 00
00 e0 07 ec ff ff ff 03 78 00 00 80 ff c0 ff f2
df 0e 00 00 fe eb ef ff 17 00 00 40 ff 7f 00 c0
8f 11 ff 81 ff 3f 06 00 00 f0 ff 3f f7 03 a8 0e
00 ff 0f 00 af fe ff 1f 01 80 3f 00 a0 fb ff 51
5b 01 e0 17 f4 17 6a 25 ee 2f 00 52 ff 7f 82 c0
````

To add auto config to a game you first do several dump attempts and to see if at least one of the checksum always stays the same and then you just replace the second checksum in nes.txt with that checksum.

Once you have edited the nes.txt and tested it to confirm it works you can do a pull request or post your edited nes.txt in the Discussions section so that it can be updated for everyone. 