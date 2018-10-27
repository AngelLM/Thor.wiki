# LIST OF MATERIALS
## 3D Printing
* 4x Kg of filament

## Stepper Motors
\#   | Type | Length | Holding Torque | Etc. | Shops | Location
:--- | :--- | :----- | :------------- | :--- | :--- | :--- 
1 | Nema 17 | 40mm | 39.22 N.cm |  | [StepperOnline](http://www.omc-stepperonline.com/nema-17-bipolar-stepper-12v-04a-40ncm567ozin-17hs150404s-p-14.html), [AliExpress](https://www.aliexpress.com/item/CE-certification-1pcs-4-lead-Nema17-Stepper-Motor-42-motor-Nema-17-motor-42BYGH-1-7A/32377416566.html) | Articulation 1
3 | Nema 17 | 34mm | 121.2 N.cm | 5:1 mechanical reduction | [StepperOnline](http://www.omc-stepperonline.com/gear-ratio-51-planetary-gearbox-with-nema-17-stepper-motor-17hs130404spg5-p-140.html), [AliExpress](https://www.aliexpress.com/item/Gear-ratio-5-1-Planetary-Gearbox-stepper-motor-Nema-17-Planetary-Gearbox-3d-printer-motor-17HS13/32526832642.html) | Articulation 2 & 3
3 | Nema 17 | 34mm | 21.57 N.cm |  | [StepperOnline](http://www.omc-stepperonline.com/nema-17-stepper-motor-34mm-12v-04a-26ncm37ozin-17hs130404s-p-166.html), [AliExpress](https://www.aliexpress.com/item/High-Quality-New-Nema-17-Stepper-Motor-bipolar-4-leads-34mm-12V-0-4A-26Ncm-36/32710198666.html) | Articulation 4, 5 & 6

## Belts & Pulleys
### Belts
\#   | Type | Length  | Width  | Shops
:--- | :--- | :----- | :--- | :---
2 | GT2 Closed Belt | 208mm (104 teeth) | 6mm | [RobotDigg](https://www.robotdigg.com/product/281/208mm-104-tooth-2GT-closed-loop-belt)
1 | GT2 Open Belt   | 1m | 6mm | [RobotDigg](http://www.robotdigg.com/product/10/Open-Ended-6mm-Width-GT2-Belt), [RepRapWorld](https://reprapworld.com/products/linear_motion/timing_belt_1m_x_5mm_2_5mm_pitch_t2_5/)

### Pulleys
\#   | Type | Number of Teeth | Shops |
:--- | :--- | :-------------- | :--- |
3 | GT2 Pulley | 20  | [RobotDigg](http://www.robotdigg.com/product/145/UM-GT2-Pulley-20-Tooth-5mm-or-6mm-Bore)
2 | GT2 Pulley | 40  | [RobotDigg](http://www.robotdigg.com/product/116/2gt-pulley-40-tooth-5mm-bore)

## Bearings
\#   | Type | Shops
:--- | :--- | :---
1  | 16014zz |[Thingiverse (3D printed)](http://www.thingiverse.com/thing:2194668), [Createc3D](https://createc3d.com/shop/es/rodamientos-y-acoples/337-comprar-rodamiento-16014zz-16014-2rs-precio-oferta.html)
11 | 625ZZ Bearing | [RobotDigg](http://www.robotdigg.com/product/63/625ZZ-Ball-Bearing)
2  | MF84ZZ Bearing  | 

## Rods
\#   | Length (mm) | Diameter (mm)
:--- | :---------- | :------------
2 | 14   | 4
1 | 14,5 | 5
1 | 32   | 5
1 | 102  | 5
1 | 128  | 5

## Bolts & Nuts
### Bolts
\#   | Size | Length (mm)
:--- | :--- | :----------
2  | M3 | 10
6  | M3 | 6
46 | M3 | 8
1  | M3 | 10
15 | M3 | 12
9  | M3 | 16
4  | M3 | 18
8  | M3 | 25
8  | M3 | 28
8  | M3 | 30
13 | M3 | 40
8  | M3 | 46
1  | M5 | 18

### Nuts
\#   | Size | Etc
:--- | :--- | :---
2 | M2 | -
90 | M3 | -
1  | M5 | Self-Locking Nut

## Electronics
\#   | Part | Description
:--- | :--- | :----------
1 | Arduino Mega  | -
1 | Micro Endstop | -
7 | Fans          | 40 x 40 x 10mm (stepper motor cooling)

### Control PCB V2 (current version)
\#   | Part | Reference | Description | Shops
:--- | :--- | :--- | :---------- | :---
1   | PCB | - | - |
8   | A4988 Stepper Motor Driver | - | - | [Pololu](https://www.pololu.com/product/1182), [AliExpress](http://aliexpress.com/item/Free-Shipping-10pcs-lot-Reprap-Stepper-Driver-A4988-Stepper-Motor-Driver-Module-with-Heatsink-3D-Printers/1939593528.html)
8   | 100uF Capacitor | C1, C2, C3, C4, C5, C6, C7, C8 | 16V SMD| [AliExpress](http://aliexpress.com/item/50pcs-100UF-16V-6-3mm-5-4mm-SMD-electrolytic-capacitor/32320755060.html), [RS](http://es.rs-online.com/web/p/condensadores-de-aluminio/5370433/)
8   | 100kΩ Resistor | R9, R10, R11, R12, R13, R14, R15, R16 | SMD 1206 | [AliExpress](http://aliexpress.com/item/1206-SMD-Resistor-5-100K-ohm-5000pcs-lot/32308248265.html), [RS](http://es.rs-online.com/web/p/resistencias-fijas-para-montaje-en-superficie/7219986/)
8   | 10kΩ Resistor | R1, R2, R3, R4, R5, R6, R7, R8| SMD 1206 | [AliExpress](http://aliexpress.com/item/1206-SMD-Resistor-5-10K-ohm-5000pcs-lot/32307467056.html), [RS](http://es.rs-online.com/web/p/resistencias-fijas-para-montaje-en-superficie/0153999/)
3   | 620Ω Resistor | RLED1, RLED2, RLED3 | SMD 1206 | [AliExpress](http://aliexpress.com/item/1206-SMD-Resistor-5-620-ohm-5000pcs-lot/32307427652.html), [RS](http://es.rs-online.com/web/p/resistencias-fijas-para-montaje-en-superficie/6696531/)
3   | LED | DLED1, DLED2, DLED3 | SMD 1206 | [AliExpress](http://aliexpress.com/item/100pcs-lot-1206-SMD-LED-light-Package-LED-Package-Red-White-Green-Blue-Yellow-1206-led/32668226209.html), [RS](http://es.rs-online.com/web/p/led-visibles/8886095/)
1   | 1N4004 Diode | D1 | THT | [RS](http://es.rs-online.com/web/p/diodos-schottky-y-rectificadores/6289029/)
1   | MF-R700 Fuse | F1 | THT | [RS](http://es.rs-online.com/web/p/fusibles-con-pines-de-conexion-rearmables/6478645/)
169 | Male Pins | PM, PS, PT, PA, PDIG | THT | [AliExpress](http://aliexpress.com/item/1-lot-10pcs-1x40-Pin-2-54mm-Single-Row-Female-10pcs-1x40-Male-Pin-Header-connector/32270625162.html)
2   | PCB Terminal Block | POWERPIN1, SW1 | 1x2 THT | [AliExpress](http://aliexpress.com/store/product/20pcs-KF301-2P-2-Pin-Plug-in-Screw-Terminal-Block-Contor-5-08mm-Pitch/1252082_32704901842.html), [RS](http://es.rs-online.com/web/p/bloques-terminales-para-pcb/4258720)
128 | Female Pins | U1, U2, U3, U4, U5, U6, U7, U8 | - | [AliExpress](http://aliexpress.com/item/1-lot-10pcs-1x40-Pin-2-54mm-Single-Row-Female-10pcs-1x40-Male-Pin-Header-connector/32270625162.html)
24  | Jumpers | - | - | [AliExpress](http://aliexpress.com/store/product/200pcs-Pin-Header-Jumper-blocks-Connector-2-54-mm-for-3-1-2-Hard-Disk-Drive/323553_32760056241.html)
2   | Fan | - | 40mm | [AliExpress](https://www.aliexpress.com/item/2017-High-Qualirty-12V-2-Pin-40mm-Computer-Cooler-Small-Cooling-Fan-PC-Black-F-Heat/32675038510.html)
1   | Bus Wire 2x36| - | Optional

### Commercial Opto-Sensors (current version)
\#   | Part | Description | Shops
:--- | :--- | :---------- | :---
4  | Optical Endstop | - | [AliExpress](https://www.aliexpress.com/item/LERDGE-Optical-Endstop-3D-Printer-Parts-Optical-Switch-Sensor-Photoelectric-Light-Control-Limit-Switch-Module-with/32817734162.html)

### Control PCB V1 (deprecated)
\#   | Part | Description
:--- | :--- | :----------
1   | Copper Plate | 120mm x 91mm
7   | A4988 Stepper Motor Driver | -
7   | 100uF Capacitor | 25V THT
7   | 10kΩ Resistor | THT
97  | Male Pins | -
112 | Female Pins | -
1   | Barrel Jack Connector | - 
1   | Fan | 80mm
1   | Bus Wire | 2x36

### Custom Opto-Sensors (deprecated)
\#   | Part | Description | Shops
:--- | :--- | :---------- | :---
4  | Copper Plate | 36mm x 16mm | -
12 | Male angled pin | - | -
4  | 10kΩ Resistor | THT | [AliExpress](https://www.aliexpress.com/item/Best-Price-100pcs-resistor-pack-10k-ohm-1-4W-10k-Metal-Film-Resistor-10kohm-0-25W/32524294076.html)
4  | 220Ω Resistor | THT | [AliExpress](https://www.aliexpress.com/item/Best-Price-100pcs-resistor-pack-220-ohm-1-4W-220R-Metal-Film-Resistor-220ohm-0-25W/32524293002.html)
4  | Optocoupler | ITR9608 | [AliExpress](https://www.aliexpress.com/item/10pcs-ITR9608-ITR-9608-DIP-4-Opto-photo-Interrupter-Optical-Sensor-DIP4-Best-quality-new-Free/32657347266.html)
1  | 3m of wire | - | -
5  | 3 Wire connectors | Female-Female | -