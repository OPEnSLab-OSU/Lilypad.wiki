

<details open>
<summary><h1>⬇ Software Install</h1></summary>

1. Follow the LoomV4 [installation steps](https://github.com/OPEnSLab-OSU/Loom-V4#install).
2. Use Loom4 version committed June 13, 2023 ([63b8fd5](63b8fd5571925c7c8485da7fb281c45754fe824b)) or later by downloading repository and replacing Loom library folder contents at (for Windows) ```C:\Users\_____\AppData\Local\Arduino15\packages\loom4\hardware\samd\4.3.0\libraries\Loom``` with the repository folder.
3. Clone the LilyPad repo to the Arduino folder with:
```git clone https://github.com/OPEnSLab-OSU/Lilypad``` or by downloading as a zip archive and unzipping.
4. Move the Adafruit_VEML7700_library_Altered folder to your computer's Arduino libraries folder.
5. Inside the Arduino IDE [Library Manager](https://www.arduino.cc/en/Guide/Libraries), install the [OneWire](https://www.arduino.cc/reference/en/libraries/onewire/) (tested with version 2.7.3) and [DallasTemperature](https://www.arduino.cc/reference/en/libraries/dallastemperature) (tested with version 3.9.0) libraries.
6. Modify the ArduinoMqttClient library according to [issue 53](https://github.com/arduino-libraries/ArduinoMqttClient/issues/53): replace != condition with < in [line 213](https://github.com/arduino-libraries/ArduinoMqttClient/blob/03d2faff0520f34a0734e2e7a5588f68bccd1fc5/src/MqttClient.cpp#L213) of ArduinoMqttClient/src/MqttClient.cpp.

</details>
<hr>
<details open>
<summary><h1>📶 LTE Shield Initialization</h1></summary>

1. In the Arduino IDE go to ```File > Examples > Loom > Lab Examples > WC_FastRegister``` or get the most recent version from [Github](https://github.com/OPEnSLab-OSU/Loom-V4/blob/main/examples/Lab%20Examples/WC_FastRegister/WC_FastRegister.ino).
2. Set the ```MOBILE_NETWORK_OPERATOR``` on line 20 to one of the options listed in lines 15-19.
3. Lookup the appropriate [Mobile Country Code (MCC) and Mobile Network Code (MNC)](https://mcc-mnc-list.com/list) for the carrier in your deployment location.
4. For the op structure (currently on lines 103-107 and setup for AT&T), change the ```op.shortOp``` and ```op.longOp``` to match the name of the carrier you have selected, and the ```op.numOp``` to match the combined MCC and MNC.

![image](https://github.com/OPEnSLab-OSU/Lilypad/assets/11322073/ea3b1915-4514-45d3-a5b7-8ff443ac0ab3)

5. Upload the file to a Feather MO stacked on the LTE board, and open the serial monitor when completed. If using without a serial monitor connection, first comment out the ```while (!Serial.available());``` on line 74. 

6. If using the serial monitor, the following messages confirm successful initialization (italicized variable names will be replaced by ones of your choice). Alternatively, the blue LED on the 4G board will only flash once registered.
- Set mobile network operator to _MOBILE_NETWORK_STRINGS[MOBILE_NETWORK_OPERATOR]_
- APN successfully set
- Network _op.longOp_ registered

</details>
<hr>
<details open>
<summary><h1>⬆️ Lilypad Sketch Modification and Upload</h1></summary>

1. Open ```src/LilyPad4G/LilyPad4G.ino``` from the folder you cloned or downloaded from the Github repository.
2. Modify the COLLECTION_NAME on line 13 to match the device e.g. LP1. This will be how the device will be identified on MongoDB.
3. Modify the third entry in the Loom_Hypnos hypnos object creation on line 38 to match the time zone the device will be deployed in. The list of options is available from the [Loom library](https://github.com/OPEnSLab-OSU/Loom-V4/blob/0a2f8fa814d40a4ef25e822e79fa749b4710098d/src/Hardware/Loom_Hypnos/Loom_Hypnos.h#L30).
4. Create a file called `arduino_secrets.h` in the `LilyPad4G` folder
5. Add the following template and replace the text bracketed by underscores with the correct values for your broker.
```cpp
/* arduino_secrets.h */

#define NETWORK_APN "hologram"
#define NETWORK_USER ""
#define NETWORK_PASS ""

#define SECRET_BROKER "_put.your.secret.broker.here_"
#define SECRET_PORT _1234_
#define DATABASE "_Database_Name_"
#define BROKER_USER "_Username_"
#define BROKER_PASS "_Password_"
```
6. Verify the code
7. Plug in the Feather M0
8. Choose the Loomified Feather M0 board profile
9. Choose the port the Feather is connected to.
10. Upload the code.

</details>