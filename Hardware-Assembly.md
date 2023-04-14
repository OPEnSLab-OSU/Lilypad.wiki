<details open>
<summary><h1>🛠️ Initial Assembly</h1> - Click to view initial assembly steps</summary>

### Hypnos:
1. Assemble short male headers to underside and short female headers on the top side
2. Insert coin cell battery for RTC
3. Add SD card for logging
![hypnos_parts](https://user-images.githubusercontent.com/71784728/231924572-1d53fd61-329a-4dc0-adea-2878e81b820a.jpg)
### Feather M0 Proto:
1. Solder short male headers to the underside
![feather_parts](https://user-images.githubusercontent.com/71784728/231924647-a9b8d235-a19f-401d-be91-4d870b0f6329.jpg)
### Sparkfun LTE:
1. Solder male headers to board
2. Switch positions: SHIELD & HARD
3. Insert SIM card
![4g_parts](https://user-images.githubusercontent.com/71784728/231924680-5d5c6135-1b47-4f1f-beab-4625c0b0d8a7.jpg)
![4g_soldered_top](https://user-images.githubusercontent.com/71784728/231924696-a224330d-009b-4b6d-b540-cad70c7d8cfb.jpg)
### Lilypad PCB:
1. Assemble surface mount components and reflow
![pcb_smd](https://user-images.githubusercontent.com/71784728/231924802-dc374c2c-8af7-4d64-be26-2774339266b0.jpg)
2. Solder short female headers to the PCB
3. Solder screw terminals in corresponding spots
4. Add power switch
![pcb_th](https://user-images.githubusercontent.com/71784728/231924833-23fb0f01-a90e-4a0f-b334-e59fd956ede5.jpg)
### Battery:
1. Make a tiny slice in battery casing (make sure to not cut into a cell)
2. Insert the 10k thermistor and tape to secure 
3. Place heat shrink round battery JST and thermistor
![battery_parts](https://user-images.githubusercontent.com/71784728/231924881-bb2b6cc7-dacf-465b-b399-beb640ab4b39.jpg)
![battery_opt](https://user-images.githubusercontent.com/71784728/231925106-22d8d4b6-6bed-4900-837c-c1f8d6c94bf7.gif)
### VEML7700, SHT31, DS18B20:
1. Cut wire to appropriate length
2. Strip and tin wire ends

</details>
<hr>
<details open>
<summary><h1>🪷 Lilypad Assembly</h1> - Click to view lilypad assembly steps</summary>

1. Directly solder the Sparkfun LTE board to the underside
![pcb_4g_solder_side](https://user-images.githubusercontent.com/71784728/231925212-a99ee019-a4f6-4e79-8571-29054c3b7532.jpg)
2. Stack the assembled Feather M0 onto the Hypnos PDB and slot into the female headers
![stackup](https://user-images.githubusercontent.com/71784728/231925236-1833a501-512d-4c13-8a5a-588b5d9ddbce.jpg)
![hypnos_feather_front](https://user-images.githubusercontent.com/71784728/231925255-5086dcda-50b4-48dd-8a63-77909d1195d3.jpg)
3. Screw in sensors to their respective ports
![left_connections](https://user-images.githubusercontent.com/71784728/231925276-ba3d41cf-fbc8-49a1-ae23-0f40fa6cdeee.jpg)
4. Screw in thermistor and plug in battery
![right_connections](https://user-images.githubusercontent.com/71784728/231925298-6cd96b4a-4359-4115-b91c-80018743d27a.jpg)

</details>