This tutorial shows you how to prepare your Arduino IDE for the ESP32 development board.

First things firts!

Remember donwnload and install Arduino IDE on your computer before from [Arduino oficial site](https://www.arduino.cc/en/software).


If you feel more confortable with Video tutorials, there is a tons of those on youtube.
[Here](https://youtu.be/CD8VJl27n94?feature=shared) I share you a good one made by [@SyntheticState](https://www.youtube.com/@SyntheticState).



# Add ESP32 board source to Arduino IDE
Open Arduino IDE and go to "File" > "Preferences"

![image](https://github.com/adgallardoa/ESP32_Workshop/assets/11098370/b132495e-f8b4-4a39-b054-2466389dcb7c)

On Aditional board URL Manager add

`https://dl.espressif.com/dl/package_esp32_index.json`

and clic "OK"

![image](https://github.com/adgallardoa/ESP32_Workshop/assets/11098370/5f884a89-dc2d-43b4-a012-0195f65905d7)

# Install ESP32 modules on Arduino IDE

clic on "Tools" > "Board:..." > "Board Manager"

![image](https://github.com/adgallardoa/ESP32_Workshop/assets/11098370/09c3c038-bfc2-435c-8ec3-a20ffc9ba470)

Then write "ESP32" on searchbar and clic on install of "esp32" by "Espressif Systems"

![image](https://github.com/adgallardoa/ESP32_Workshop/assets/11098370/63363c5b-cdc8-4311-9e20-dcdfc5a752eb)

The manager will start to install the boards on the IDE.

# Select ESP32 board
Go to "Tools" > "Board:..." > "ESP32 Arduino" > "ESP32 Bev Module"


![image](https://github.com/adgallardoa/ESP32_Workshop/assets/11098370/7029123c-e536-4b3a-ac55-1ef0e1fcef2e)

And your Arduino IDE It's ready for ESP32 devices!
