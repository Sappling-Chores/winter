<div align="center">

# winter

![alt text](ASSET/r1.png)

</div>

Two macropad I built to play games for winter because I hate taking my hands out of the blanket.

Features:


* It is very compact and could be carried as keychain. 
* There are two of it because I want to challenge my brother to a fighting game on his birthday.
* It features wireless connection with BLE 5.4 capability.
* It has a 128x32 oled screen which makes the overall experience feedbackish(doesn't mean anything just made the word) and cool.


# BOM

| S.No | Component | Qty | Unit Price (INR) | Total (INR) | Unit Price (USD) | Total (USD) | Source / Link |
|---|---|---|---|---|---|---|---|
| 1 | Seeed XIAO nRF52840 | 2 | 1250.00 | 2500.00 | 13.46 | 26.92 | https://robu.in/product/seeed-studio-xiao-ble-nrf52840/ |
| 2 | 128x32 OLED display | 2 | 200.00 | 400.00 | 2.15 | 4.31 | https://robu.in/product/blue-oled-display-module/ |
| 3 | MX switches | 4 | - | Self provided | - | Self provided | https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/ |
| 4 | Womier retro cherry PBT keycaps | 1 set | - | Self provided | - | Self provided | https://curiositycaps.in/products/womier-retro-white-blue-red-cherry-doubleshot-pbt-keycaps |
| 5 | Hotswap sockets | 4 | - | Self provided | - | Self provided | https://www.lcsc.com/product-detail/C41430893.html |
| 6 | LEDs | - | - | Self provided | - | Self provided | Self provided |
| 7 | PCB | 1 | 1000.00 | 1000.00 | 10.77 | 10.77 | Robu.in PCB printing service |
| 8 | M2 x 5mm brass heat-set insert (pack of 10) | 1 | 50.00 | 50.00 | 0.54 | 0.54 | https://robu.in/product/m2-x-5mm-brass-insert-10-pcs/ |
| 9 | M2 x 8mm hex socket head screw, SS304 | 10 | 2.60 | 26.00 | 0.03 | 0.28 | https://onlyscrews.in/products/m2-x-8mm-hex-allen-socket-head-ss-304-screw-dia-2mm-length-8mm |
| 10 | 1N4148W diode (SOD-123) | 4 | - | Self provided | - | Self provided | https://www.lcsc.com/product-detail/C81598.html |
| 11 | Witty Fox 1000mAh 3.7V Li-Po battery | 2 | 222.00 | 444.00 | 2.39 | 4.78 | https://robocraze.com/products/witty-fox-1000mah-rechargeable-3-7v-lithium-polymer-battery |
|  | TOTAL |  |  | 4420.00 |  | 47.60 |  |


## Schematic and PCB:

[Schematic]

![alt text](ASSET/schematic.svg)  

[PCB]

![alt text](ASSET/pcb_B_Cu.svg)  
![alt text](ASSET/pcb-F_Cu.svg)  

![alt text](ASSET/pcb_3d_front.png)  
![alt text](ASSET/pcb_3d_back.png)

## Cad



## Firmware:

For this macro-pad, I have used [zmk-firmware](https://zmk.dev/docs), visit the link to get more information.  
download the binary file from [here](https://github.com/Sappling-Chores/zmk-keyboard-winter/actions/runs/52097986898).  
If you want to look at the code of the firmware, visit: [sappling-chores/zmk-keyboard-winter](https://github.com/Sappling-Chores/zmk-keyboard-winter)

## Build and Configuration

----

[Prerequisite]

* Access to soldering iron and basic soldering skill. 
* Access to 3D printer.
* All the necessary components / material should be present.

----

1. Solder header pins to Micro controller board and OLED 128x32 SSD1306.
2. Solder wires(red and black) to BAT+ and BAT- pad of the board.
3. Solder Components (i.e. Hotswap socket, SEEED XIAO nRF52840, DIODES, OLED 128X32 SSD1306, SK6812) on the PCB
4. Pass the wires connected with BAT+ and BAT- pads through the cutout made on the pcb and connect BAT- to gnd and BAT+ as given in the schematics.
5. (Optional) Connect all the components in latching switch circuit exactly as in the schematic.
6. Recheck every connection one more time which also includes that solder is not over flowing or it doesn't make any unnecessary joints.
7. Connect the board with a USB cable, [download](https://github.com/Sappling-Chores/zmk-keyboard-winter/actions/runs/52097986898) the binary file and paste the file in the firmware folder of the mcu board.
8. Using a soldering iron, insert the heatset into the screw hole inside the enclosure. And secure the PCB with M2 screws.
9. Connect the battery and enjoy!!

## LICENSE

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)

---

You are free to:

- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material

The licensor cannot revoke these freedoms as long as you follow the license terms.

---

Under the following terms:

- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made.
- **NonCommercial** — You may not use the material for commercial purposes.
- **No additional restrictions** — You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

---

No warranties are given. For more details, see the [full license](https://creativecommons.org/licenses/by-nc/4.0/).

© 2026 Sappling-Chores. 
All rights reserved for materials not covered by the license.

## Contact:

If you are reading this, drop me a dm: [@ayysappling](https://instagram.com/ayysappling)


