## Device specs

* SOC: RTL8380(?) suspected, but not sure
* DRAM: 256MB DDR3 - Varies (Samsung K4B2G1636f-BYMA and Nanya observed in the wild)
* Flash 32MB - Varies (GigaDevice 25Q256-DF1R and Winbond observed in the wild)
* GPIO expander -  RTL8231
* PSE - TPS23861 Quad Port 802.3at PSE Controller
* Ethernet:
  * (4) 1 Gigabit ports with PoE
  * (4) 1 Gigabit ports with PoE

## PCB image

![tp-sg2008p-top-pcb](https://user-images.githubusercontent.com/2610559/178882168-f4cba27e-b152-4660-b129-3ac49d98b8f6.jpg)
![tp-sg2008p-pcb-back](https://user-images.githubusercontent.com/2610559/179830158-2abe022a-5fd2-48bf-bffc-80abcb8a9853.jpg)

## PCB reworks

### Adding a RESET button

To add a RESET button, populate the following components:

| Footprint | Component | Comment              |
|-----------|-----------|----------------------|
| D3        | BAT54A    | Dual Schottky diode  |
| R132      | 33Ω 0402  | 0Ω to 50Ω acceptable |
| SW1       | Switch    | Vertical pushbutton  |

### Removing ROM from reset chain

When the system is in RESET, the ROM is held in reset as well. This makes it impossible to use an external programmer withouth removing the ROM chip. To disable the ROM reset

* Temporarily remove R486

### RESET and watchdog circuit

![TL-SG2008P reset and watchdog](https://user-images.githubusercontent.com/2610559/180612847-17651d75-43db-41b4-9c94-cf8a3e9b3c9a.svg)

## OEM IDs

Upon extracting the squashfs image of firmware 1.0.2, a number of JSON files can be found. Each file contains an "id" string of 16 hexadecimal numbers. It is not clear if this is the same as the "product_id" field in the image update header. The following table summarizes the IDs:

| Name          | 16-byte id
|---------------|---------------------------------
| OS_24G_250W	| 2304F750D32B66A2C51966F9BC9C3E23
| OS_8G_150W	| 3F3C74E7486042570D234B8D52F2E83A
| OS_8G_60W	| 39A8C9476A5605212D7DFF2C2FE6754E
| TL_SG2008	| 66772A50BA6B255092FBDA6CE6B69F7B
| TL_SG2008P_V2	| CBA6231675DF6721DB230F0ED67FC4A2
| TL_SG2008_V4	| 8C4553D0841D01E7899D994516B2ECD3
| TL_SG2210MP_V2| 113AA8F93CBDB7A628E3A098057661CA
| TL_SG2210P	| C6F8156227D166E8A8412D09815E29F4
| TL_SG2210P_V4	| 4F5EA7AB6E0604C1DAFE4581B24C9192
| TL_SG2218	| D17753A8C40EC7E9247B83228E7D755C
| TL_SG2428P_V2	| 7977BD21C88F3F5E7F636B4AC6EAD4B3
| TL_SG2428P_V4	| BEEAF3403F29F6035AAC2429EBCF54ED
| TL_SG3210	| EBBE93F5D7E4DE41DD95F8C510575D7D
| TL_SG3428	| 6E334FF4440667418610E0057AD4418C
| TL_SG3428MP	| 19BF7653DF8A47C7ED94DE813AD4AAFC
| TL_SL2428P_V4	| CA4B51F7378F0730F8583780F0E4C3FB

#### Support list from vendor image

Dumping vendor images yields the following support list:

``` JSON
    "support-list":[
        {"productId":"0B1E5EAA7C96DEB0AD0A8A3F64822D7A", "name": "TL_SG2218", "sw_version": "0x010102", "fl_version": "0x010300", "img_flag": "0x8"},
        {"productId":"505F5966B05D5A4B444F015CB8743D90", "name": "TL_SL2428P_V4", "sw_version": "0x041403", "fl_version": "0x010300", "img_flag": "0x06"},
        {"productId":"49C37E77944FA5C3287525063A486A98", "name": "TL_SG3428", "sw_version": "0x010102", "fl_version": "0x010300", "img_flag": "0x8"},
        {"productId":"DA53812C51C22AF58F0B1FC82B99F6ED", "name": "TL_SG3428MP", "sw_version": "0x010102", "fl_version": "0x010300", "img_flag": "0x8"},
        {"productId":"9A19F2AD4603805F90E6E0B089AA3FA1", "name": "TL_SG2008", "sw_version": "0x030002", "fl_version": "0x010300", "img_flag": "0x8"},
        {"productId":"A488075FB4900102F58FCF472F628EA2", "name": "TL_SG2210P", "sw_version": "0x031402", "fl_version": "0x010300", "img_flag": "0xa"},
        {"productId":"F872968B2E16D0C650FD4A5F8C78D0AF", "name": "TL_SG3210", "sw_version": "0x030002", "fl_version": "0x010300", "img_flag": "0xb"},
        {"productId":"DB3F08FC1CB62F3D72859E8538E5FB99", "name": "OS_8G_60W", "sw_version": "0x010002", "fl_version": "0x010300", "img_flag": "0x8"},
        {"productId":"4F3EB82555998A2A9E4B42F4251FDE31", "name": "OS_8G_150W", "sw_version": "0x010002", "fl_version": "0x010300", "img_flag": "0x8"},
        {"productId":"47B3190BD5D3BBD68BCD6914DAE1456B", "name": "OS_24G_250W", "sw_version": "0x010102", "fl_version": "0x010300", "img_flag": "0x8"},
        {"productId":"95FBF0B32981651C7B757D65B068DA60", "name": "TL_SG2210P_V4", "sw_version": "0x040001", "fl_version": "0x010300", "img_flag": "0x0"},
        {"productId":"C5A6C9324776E6D0F8DD5A11458551A0", "name": "TL_SG2008P_V2", "sw_version": "0x020001", "fl_version": "0x010300", "img_flag": "0x0"},
        {"productId":"6E3834D359FD6BE0625ADEAF9FB0C249", "name": "TL_SG2008_V4", "sw_version": "0x040001", "fl_version": "0x010300", "img_flag": "0x0"},
        {"productId":"3DA120463465AD0814A40E6672DAD4FF", "name": "TL_SG2428P_V2", "sw_version": "0x020001", "fl_version": "0x010300", "img_flag": "0x0"},
        {"productId":"EEE2FE2E05CFD3AA87779D1EC1EF9B39", "name": "TL_SG2210MP_V2", "sw_version": "0x020001", "fl_version": "0x010300", "img_flag": "0x0"},
        {"productId":"C6685B62EA75065888AECABFA0A4DA04", "name": "TL_SG2428P_V4", "sw_version": "0x040000", "fl_version": "0x010300", "img_flag": "0x0"}
    ]

```
