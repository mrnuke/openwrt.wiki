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

