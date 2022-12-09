# Hardware Setup:
## Assembly Steps:
1. Assemble stacking headers to Hypnos; insert coin cell battery for RTC and SD card
2. Add male headers to the Feather M0 and stack them on top of the Hypnos
3. Solder SMD components to the Lilypad PCB followed by female headers for the Hypnos to attach
4. Cut the trace the yellow line is pointing to and solder a wire from pin 11 on the Hypnos to the spot with the purple arrow 

    <img src="https://user-images.githubusercontent.com/71784728/206608791-29559c99-477d-467e-992b-a7a28d1738e0.png" alt="trace cut" height="300"/>
    <img src="https://user-images.githubusercontent.com/71784728/206609770-7273eb52-bb41-4ecf-b266-7743d7f6e84f.png" alt="bodge wire guide" height="300"/>

5. Attach the SHT35 temperature and humidity probe, VEML7700 Lux sensor, and DS18B20 temperature probe to their respective ports
6. Solder the battery thermistor and solar panel input connector
7. Solder Sparkfun LTE board to the back of the Lilypad PCB w/ only male headers to maintain a low stack profile
8. Plug in the LiPo battery and flip on the power switch

# Software Setup:
## Steps:
1. Add the following data to a arduino_secrets.h file in the same directory as the LilyPad4G.ino sketch...
    ``` cpp
    #define NETWORK_APN "hologram"
    #define NETWORK_USER ""
    #define NETWORK_PASS ""
    #define SECRET_BROKER "<INSERT_BROKER_HERE>"
    #define SECRET_PORT <INSERT_PORT_HERE>
    #define DATABASE "<SET_DB_NAME_HERE>"
    #define BROKER_USER "<INSERT_USER_HERE>"
    #define BROKER_PASS "<INSERT_PASS_HERE>"
    ```
1. Remove Hypnos and connect Feather directly to the Lilypad PCB
2. Flip the Sparkfun LTE board switch to shield mode
3. In the Arduino IDE select the Loomified Feather M0 as your board
4. Go to ```File > Examples > Sparkfun LTE Sheild Arduino Library > 00_Register_Operator``` and upload the sketch
5. After the LTE registers add the Hypnos back w/ the Feather, edit the secrets.h file, and upload the LilyPad4G.ino sketch

## Debug:
At the top of LilyPad4G.ino...
``` cpp
// UNCOMMENT THE FOLLOWING LINE TO USE INTERNET
#define USE_INTERNET
// UNCOMMENT THE FOLLOWING LINE TO USE RTC INTERRUPT
#define USE_RTC_INT
#define DEBUG_DELAY 5 // Sets delay time when rtc interrupt isnt used
```
* Commenting out the USE_INTERNET definition will inhibit the device from uploading sensor data using LTE
* Commenting out the USE_RTC_INT will disable the interrupt and sleep allowing for serial monitoring
* DEBUG_DELAY is the delay used when USE_RTC_INT is commented out


