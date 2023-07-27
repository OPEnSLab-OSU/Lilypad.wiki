<details open>
<summary><h1>🛠️ Case Assembly</h1> - Click to view case assembly steps</summary>

### Parts required
<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/71784728/a248ae31-91cb-4027-82e8-ccdcfee9880b" width=400>

- PCBs: [Feather M0](https://www.adafruit.com/product/2772), [Hypnos v3.2](https://github.com/OPEnSLab-OSU/OPEnS-Hypnos/tree/master/Hypnos%20V3.2), [Lilypad](https://github.com/OPEnSLab-OSU/Lilypad/tree/main/PCB/LP_MotherBoard_v1) and [LTE](https://www.sparkfun.com/products/14997)

- [VEML7700 right angle](https://www.adafruit.com/product/5378), [SHT31](https://www.dfrobot.com/product-2160.html), and [DS18B20](https://www.adafruit.com/product/381) sensors, [four wire cable](https://www.amazon.com/Conductor-Electrical-Stranded-Extension-Automotive/dp/B0BVYXPMM4/ref=sr_1_6?crid=RZDPPX77JVVJ&keywords=4%2BConductor%2BElectrical%2BWire%2B22awg&qid=1682638333&s=industrial&sprefix=4%2Bconductor%2Belectrical%2Bwire%2B22awg%2Cindustrial%2C143&sr=1-6&th=1)

- [Pelican case](https://www.pelican.com/us/en/product/cases/micro/1030), [PG7 cable glands](https://www.mouser.com/ProductDetail/546-1427NCGPG7B), [silicone sealant](https://www.amazon.com/gp/product/B0002UEPVI/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1), [silicone grease](https://www.grainger.com/product/SUPER-LUBE-Multipurpose-Grease-White-45NA53), [stepped drill bit](https://www.mcmaster.com/8841A21/)

- [Lithium ion polymer battery](https://www.adafruit.com/product/5035), [thermistor](https://www.adafruit.com/product/372), and [heat shrink](https://www.amazon.com/gp/product/B084GDLSCK/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

- [Solar panel](https://voltaicsystems.com/6-watt-panel/)

### Case Modifications
- Take the rubber insert out of the case.
- Start by marking and punching the locations of the holes for the cable glands: two in each of the narrow sides with each hole should be approximately 10mm down from the fillet, and 10mm to the left and right of the middle.
- Drill the four holes in the pelican case for the PG7 glands using the 1/2" stepped bit. 

<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/4020f22d-fecf-4eec-8dab-6245e84542dd" width=400>

- For each PG7 cable gland, put silicone sealant on the threads, insert into the case, and screw on the nut on the inside. Loosen the nuts ont he outside.

<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/aa6c9a8e-82b4-47ec-ae89-899795bced73" width=400>

- Cut out a rectangle from the case insert on each narrow end to accommodate the nuts.
<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/891690d0-15d5-4270-9904-cfe6dd42cf5b" width=400 />

- Place the insert back into the case ensuring that the rim is seated completely
<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/5711aafa-78c2-4aee-abda-25865cb0e551" width=400 />

### Battery Connection
- Plug the LiPo battery into the JST connector on the Lilypad PCB.
- Screw the thermistor wires into terminals shown in the image below (wire orientation does not matter)

<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/71784728/0c40c6c1-a5fe-445a-97f9-5a2b0002628e" width=400 />

### PCB and Battery Placement
- Place the PCB stack and battery into the pelican case like the image below
- Ensure the battery is in the same orientation as shown

<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/71784728/26a75d8e-7cc0-45ec-8f40-5ae4ad806e4a" width=400 />

### Solar Panel Modifications
- Cut off the connector on the end of the solar panel cable, strip back the outer and inner jackets, and tin the wires.
- Route the solar panel cable through the top right cable gland.
- Screw in the positive and negative wires into the bottom right screw terminal in the correct terminals: positive adjacent to thermistor screw terminals.

<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/71784728/40dd1112-c107-4b9f-8039-4de04deaa9d3" height=300 />

<img src="https://user-images.githubusercontent.com/71784728/231925298-6cd96b4a-4359-4115-b91c-80018743d27a.jpg" height=300 />

### DS18B20 Sensor
- Cut the DS18B20 sensor cable in half
- For the cable still attached to the sensor, strip back the outer jacket at the cut end by approximate 3 cm, strip back each individual wire jacket by approximately 3 mm, and tin the wires.
- Route the DS18B20 sensor cable through the top left cable gland
- Screw in the wires to the proper terminals: . Note this is easier to accomplish without the Hypnos and M0 stacked on the Lilypad PCB.

<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/dba5b59f-4ceb-4253-bb36-43ea7a73990a.png" height=400 />
<img src="https://user-images.githubusercontent.com/71784728/242975479-69c57002-2fac-46bb-a586-9fcd6e6440f5.png" height=400 />

### VEML7700 Sensor
- Cut a 30 cm length of four wire cable. Strip back the outer jacket on each end by approximate 3 cm, strip back each individual wire jacket by approximately 3 mm, and tin the wires on one end.
- Slide heat shrink onto end of cable without tinned end.
- Insert the ends of the untinned wires into the VEML7700 PCB from the back: red VCC, black Ground, yellow SCL, green or white SDA
- Solder into wire ends into place, slide the heat shrink half onto the bundle of individual wires, and heat to shrink in place.

![image](https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/807b1f2d-f4ab-4cfb-9b2b-d7b9943321d9)

- Conformally coat all electrical surfaces and let dry for 48 hours.
- Add coat of silicone sealant over the wire connections on the back, and the front of the PCB avoiding the sensor itself.

![image](https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/99a6e9d8-9f46-4f73-aa42-83f7a00a514c)

- Route the unattached side of the VEML7700 cable through the bottom left cable gland
- Screw in the wires to the proper terminals in the bottom left terminal block. From bottom to top: SDA, SCL, GND, VCC.


<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/dba5b59f-4ceb-4253-bb36-43ea7a73990a.png" height=400 />
<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/71784728/93e7d5a1-20c0-4680-b0d4-d497762220b5" height=400 />

### SHT31 Sensor
- Cut the SHT31 sensor cable in half.
- For the cable still attached to the sensor, strip back the outer jacket at the cut end by approximate 3 cm, strip back each individual wire jacket by approximately 3 mm, and tin the wires.
- Route the SHT31 cable through the bottom right cable gland to the middle left screw terminal
- Screw in the proper colored wires into the terminal block. From bottom to top: SDA, SCL, GND, VCC.

<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/dba5b59f-4ceb-4253-bb36-43ea7a73990a.png" height=400 />
<img src="https://github.com/OPEnSLab-OSU/Lilypad/assets/71784728/f2db3624-ebbb-4760-8a29-914bed6aadb6" height=400 />

### Waterproofing
- Smear silicone grease on the part of the insert that interfaces with the top lid.
- Tighten the outer nut of all cable glands around each of the cables. Do not over tighten as this will disrupt the silicone sealant around the threads and nut inside the case.

</details>