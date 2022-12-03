# Hardware Setup:
## Assembly Steps:
1. Assemble stacking headers to Hypnos; insert coin cell battery for RTC and SD card
2. Add male headers to the Feather M0 and stack them on top of the Hypnos
3. Solder SMD components to the Lilypad PCB followed by female headers for the Hypnos to attach
4. Attach the SHT35 temperature and humidity probe, VEML7700 Lux sensor, and DS18B20 temperature probe to their respective ports
5. Solder the battery thermistor and solar panel input connector
6. Solder Sparkfun LTE board to the back of the Lilypad PCB w/ only male headers to maintain a low stack profile
7. Plug in the LiPo battery and flip on the power switch

# Software Setup:
## Steps:
1. Remove Hypnos and connect Feather directly to the Lilypad PCB
2. Flip the Sparkfun LTE board switch to shield mode
3. In the Arduino IDE select the Loomified Feather M0 as your board
4. Go to File > Examples > Sparkfun LTE Sheild Arduino Library > 00_Register_Operator and upload the sketch
5. After the LTE registers add the Hypnos back w/ the Feather, edit the secrets.h file, and upload the LilyPad4G.ino sketch
