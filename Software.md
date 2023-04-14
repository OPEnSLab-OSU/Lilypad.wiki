<details open>
<summary><h1>⬇ Software Install</h1> - Click to view software installation steps</summary>

1. Follow LoomV4 installation steps from the link provided [here](https://github.com/OPEnSLab-OSU/Loom-V4)
2. Clone the repo to arduino folder with:
```git clone https://github.com/OPEnSLab-OSU/Lilypad```
3. Move the Adafruit_VEML7700_library_Altered folder to your computers Arduino libraries folder

</details>
<hr>
<details open>
<summary><h1>📶 LTE Shield Initialization</h1> - Click to view LTE steps</summary>

1. In the Arduino IDE go to ```File > Examples > Loom > Lab Examples > WC_FastRegister```
2. Change necessary lines and upload code to init LTE board

</details>
<hr>
<details open>
<summary><h1>⬆️ Lilypad Sketch Upload</h1> - Click to view sketch upload instructions</summary>

1. Open ```src/LilyPad4G/LilyPad4G.ino```
2. Create a file called `arduino_secrets.h` in the `LilyPad4G folder
3. Add the following template and fill in the correct values
```cpp
/* arduino_secrets.h */

#define NETWORK_APN "hologram"
#define NETWORK_USER ""
#define NETWORK_PASS ""

#define SECRET_BROKER "put.your.secret.broker.here"
#define SECRET_PORT 1234
#define DATABASE "Database_Name"
#define BROKER_USER "Username"
#define BROKER_PASS "Password"
```
4. Verify and upload code

</details>