# Hoeks.ma Location (HLC)

Hoeks.ma Location is way to get your location with a LoRaWAN + WiFi microcontroller.

The microcontroller scans for mac-adresses from nearby access points. Than it will send this to your server. The server will do an API call to get the location from the device.

## Software part
### 1. Install the Arduino IDE.

### 2. Import the ESP8266 Arduino files

Start Arduino and open **Preferences window**.
Enter **http://arduino.esp8266.com/stable/package_esp8266com_index.json** into Additional **Board Manager URLs** field. You can add multiple URLs, separating them with commas.
Open Boards Manager from **Tools > Board** menu and install esp8266 platform (and don't forget to select your **ESP8266 nodeMCU 1.0 for prototyping** board from Tools > Board menu **after installation**).
copied form lib: https://github.com/esp8266/Arduino

### 3 Download Telkamps lib

Download the ZIP file from Thomas Telkamp port of the IBM library:
https://github.com/tftelkamp/arduino-lmic-v1.5
Import copy / past it your Arduino\libraries folder

### 4 Upload the ino file
Upload the esp8266 test ino file test.ino from this server


I will update this wiki for the location part :D.