<details open>
<summary><h1>🛠️ Component Assembly</h1> - Click to view initial assembly steps</summary>

### Hypnos V3.2
1. Assemble short male headers to underside (control) and short female headers on the top side (feather)
2. Insert coin cell battery for RTC
3. Add SD card for logging

    <img src="https://user-images.githubusercontent.com/71784728/231924572-1d53fd61-329a-4dc0-adea-2878e81b820a.jpg" width=400 />

### Feather M0 Proto
1. Solder short male headers to the underside

    <img src="https://user-images.githubusercontent.com/71784728/231924647-a9b8d235-a19f-401d-be91-4d870b0f6329.jpg" width=400 />

### Sparkfun LTE
1. Solder male headers to board
2. Switch positions: SHIELD & HARD
3. Insert SIM card

    <img src="https://user-images.githubusercontent.com/71784728/231924680-5d5c6135-1b47-4f1f-beab-4625c0b0d8a7.jpg" height=300 />
    <img src="https://user-images.githubusercontent.com/71784728/231924696-a224330d-009b-4b6d-b540-cad70c7d8cfb.jpg" height=300 />

### Lilypad PCB
1. Put solder paste on all solder pads, set surface mount components in place, and reflow.

    <img src="https://github.com/OPEnSLab-OSU/Lilypad/blob/main/Documentation/images/LilypadPCB_design_labeled.png" height=400 />

    <img src="https://user-images.githubusercontent.com/71784728/231924802-dc374c2c-8af7-4d64-be26-2774339266b0.jpg" height=400 />

3. Solder short 12 and 16 pin female headers to the top side of the PCB for the Feather MO.
4. Solder screw terminals in corresponding spots with the openings facing out from the board.
5. Solder on power switch, then bend headers at 90 degree angle so switch is flat on PCB.

    <img src="https://user-images.githubusercontent.com/71784728/231924833-23fb0f01-a90e-4a0f-b334-e59fd956ede5.jpg" height=300 />

6. Solder short male headers to top and bottom rows of through holes on the bottom side of the PCB for the LTE board.

### Battery
1. Make a tiny slice in battery casing (make sure to not cut into a cell)
2. Insert the 10k thermistor and tape to secure 
3. Place heat shrink around the battery JST and thermistor cables, and heat to shrink.

    <img src="https://user-images.githubusercontent.com/71784728/231924881-bb2b6cc7-dacf-465b-b399-beb640ab4b39.jpg" height=300 />
    <img src="https://user-images.githubusercontent.com/71784728/231925106-22d8d4b6-6bed-4900-837c-c1f8d6c94bf7.gif" height=300 />

</details>
<hr>
<details open>
<summary><h1>🪷 Combined PCB Assembly</h1> - Click to view PCB assembly steps</summary>

1. Directly solder the Sparkfun LTE board to the underside of the Lilypad PCB

    <img src="https://user-images.githubusercontent.com/71784728/231925212-a99ee019-a4f6-4e79-8571-29054c3b7532.jpg" height=300 />

2. Stack the assembled Feather M0 onto the Hypnos PCB and slot into the female headers

    <img src="https://user-images.githubusercontent.com/71784728/231925236-1833a501-512d-4c13-8a5a-588b5d9ddbce.jpg" height=300 />
    <img src="https://user-images.githubusercontent.com/71784728/231925255-5086dcda-50b4-48dd-8a63-77909d1195d3.jpg" height=300 />


</details>