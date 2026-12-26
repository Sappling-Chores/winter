---
title: "winter"
github: "https://sappling-chores/winter"
description: "A macropad for winter cuz I hate taking my hands out of the blanket"
created_at: "2026-12-25"
total_time: ""
---

## December 25, 2026: WHY?? and Schematics

For me the worst feeling in winter is when I need to get my hands out of my blanket in order to skip through youtube videos or to switch tabs and what not. I needed to do something about it. 

Thats why I have decided to build a compact wireless macro-pad with a small screen for feedback and aesthetics. Also, since I have worked on some keyboard projects before, I already have some ideas of how keyboards work and the various processes in building it. 

### --Schematics--


I decided to build a 4 keys macro-pad in which one will be assigned to move across the layers of macros and others to control features of each layer. 

I started by placing switches and diodes in schematics and then I connected them: 

![alt text](JOURNAL_ASSETS/j1_i1.png)

then I placed the board symbol and labeled it's pins:

![alt text](JOURNAL_ASSETS/j1_i2.png)

then, I placed oled(128x64) symbol and labeled them as well:

![alt text](JOURNAL_ASSETS/j1_i3.png)

Lastly, I added a latching switch circuit which I copied from one of my previous project because I will be using a li-po battery to power the device and I would like a sleep mechanism to save power and battery life.

![alt text](JOURNAL_ASSETS/j1_i4.png)

This part was pretty intuitive to me. 

**Total time spent: 1.8h**

## December 25, 2026: PCB done!.

I started with scrolling through some of the designs of compact macropad on Pinterest, and after 1-1.5 hours of looking at absolute beauty and sketching some shitty ass outline for the device, I came up with this: 

![alt text](JOURNAL_ASSETS/j2_i1.png)

then, I imported the dxf in kicad, and placed components something like this:

![alt text](JOURNAL_ASSETS/j2_i2.png)

I did had a small issue to deal with. You see, I didnt had a nRF52840 board's footprint downloaded and I didnt want to go look for the footprint. And, because seeed xiao boards have very similar physical layout to each other, so I searched and found that seeed xiao rp2040 and nRF52840 are identical except for the pin notation of two boards which is not a big deal.

![alt text](JOURNAL_ASSETS/j2_i4.png)

Then, I routed the traces and placed some mounting holes:

![alt text](JOURNAL_ASSETS/j2_i3.png)

finally, I was done. Although, I must admit that it took longer than I expected.

**Total time spent: 4.2h**

## December 25, 2026: Added silkscreen.

Adding silkscreen I think is one of the most important part of making a PCB, it is something I call the 'soul' of a PCB, something that makes it alive, something that makes it 'yours'. So, add something you love, something that you can talk about for hours, something that makes you wanna look at it over and over again(okay maybe not too much)..

Mine looks something like this: 

![alt text](JOURNAL_ASSETS/j3_i1.png)
![alt text](JOURNAL_ASSETS/j3_i2.png)
![alt text](JOURNAL_ASSETS/j3_i3.png)

**Total time spent: 1.5h**

## December 26, 2026: Enclosure completed.

Before I started working on enclosure, I switched normal MX switch footprint to Hotswap one and also added some LEDs and did few more changes.

Then, I imported the body in fusion 360 and made the sketch of the frame with 0.5 mm clearance and 2mm wall thickness:

![alt text](JOURNAL_ASSETS/j4_i1.png)

Then, I assembled components on the PCB: 

![alt text](JOURNAL_ASSETS/j4_i2.png)

Then, I shelled the enclosure and created sketch for screw mounting hole.  
I decided to go with M2 screws to secure PCB inside the enclosure, and I plan to use heatset insert as the mounting method:

![alt text](JOURNAL_ASSETS/j4_i3.png)

Then, I added a cutout for usb port and added fillets to the edges:

![alt text](JOURNAL_ASSETS/j4_i4.png)


**Total time spent: 4.1h**

##  December 26, 2026: BOM 

# BOM
 
| S.No | Component | Qty | Unit Price (INR) | Total (INR) | Unit Price (USD) | Total (USD) | Source / Link |
|---|---|---|---|---|---|---|---|
| 1 | Seeed XIAO nRF52840 | 2 | 1250.00 | 2500.00 | 13.46 | 26.92 | https://robu.in/product/seeed-studio-xiao-ble-nrf52840/ |
| 2 | 128x32 OLED display | 2 | 200.00 | 400.00 | 2.15 | 4.31 | https://robu.in/product/blue-oled-display-module/ |
| 3 | MX switches | 4 | 0.00 | 0.00 | 0.00 | 0.00 | Self provided |
| 4 | Hotswap sockets | 4 | 0.00 | 0.00 | 0.00 | 0.00 | Self provided |
| 5 | LEDs | - | 0.00 | 0.00 | 0.00 | 0.00 | Self provided |
| 6 | PCB | 1 | 1000.00 | 1000.00 | 10.77 | 10.77 | Robu.in PCB printing service |
| 7 | M2 x 5mm brass heat-set insert (pack of 10) | 1 | 50.00 | 50.00 | 0.54 | 0.54 | https://robu.in/product/m2-x-5mm-brass-insert-10-pcs/ |
| 8 | M2 x 8mm hex socket head screw, SS304 | 10 | 2.60 | 26.00 | 0.03 | 0.28 | https://onlyscrews.in/products/m2-x-8mm-hex-allen-socket-head-ss-304-screw-dia-2mm-length-8mm |
|  | TOTAL |  |  | 3976.00 |  | 42.82 |  |
 
![alt text](JOURNAL_ASSETS/j5_i1.png)
![alt text](JOURNAL_ASSETS/j5_i2.png)
![alt text](JOURNAL_ASSETS/j5_i3.png)
![alt text](JOURNAL_ASSETS/j5_i4.png)
![alt text](JOURNAL_ASSETS/j5_i5.png)


**Total time spent: 0.6 hours**