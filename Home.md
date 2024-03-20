# What is this workshop?
Basic electronic instruments development.

![image](https://github.com/Adruino/ESP32_Workshop/assets/11098370/6a6976c4-d18b-4359-a34b-f046a3694910)

Have you ever wondered if it is possible to create a completely new automated electronic device from scratch? Such a device would be capable of performing single and repetitive tasks, like specific long-term measurements.

With the rise of the maker community in the field of electronics, this is becoming easier every day!
Today, create a new prototype for an automated electronic device. It's almost like a block game, where you buy specific cheap modules through internet vendors and then connect each module to your system. Finally, write the program with the instructions you want your new device to follow.


# Goals

This page is a complete gide to succesfully develop a digital thermometer from low cost electronic modules.
At the end of the experiences you should have your own temperature sensor connected to internet and reporting data.
The aim of this tutorial is to create bridges between customized electronics devices and other differents fields of work of study. 

On this wiki you will have everything you need to know for your own version.



# Requirements

There is some elements you need to carry out this workshop successfully, such:

* Computer ready to program our device, you can find details here.
* ESP32 development board with its USB cable.
* DS18B20 temperature sensor
* 1-Wire driver module
* OLED(I2C) - 0.91 Inch 128X32 Display Module
* Connection wires
* Access to internet by a wifi network (recommended)

last but not least, desire to program.



# Hands-on

## 1. Hello World
The most basic program you can carry-out is to control the status of an LED (on - off).

### Wiring
On this firts experience, you can controll the embedded LED on the development board withoun connect anything else to the board or you can also connect an external LED + resistor network to controll.

If you choose the fist option, then your board it's ready to program. Then, you must consider the embedded  LED is connected to the GPIO2 of the microcontroller and you cannot change that.

If you prefer connect an external LED + resistor, then you have to choose a GPIO available on the microcontroller. On this case, I suggest you use the same GPIO2 in order to made the same code example for both cases.

In bellow picture you can find the wiring schematic:

![LED_HELLO_WORLD](https://github.com/Adruino/ESP32_Workshop/assets/11098370/8efd94c5-49c6-4c6e-b447-45cc4b7e56f7)

### Program

```
/*
 * LED Test
 * 
 * This sketch shows how to control an LED connected to a microcontroller pin
 * You must take a warness with the current you will drain from the pin.
 * It must be < 10mA to avoid permanently damage the microcontroller.
 * 
 * You can use and modify this code under your own responsability 
 * 
 * by Adrian Gallardo, Cristian Orrego
 * CEAZA
 * March 2024
 */

const int LED_PIN = 2;        // GPIO where the LED is connected to

void setup() {
  pinMode(LED_PIN,OUTPUT);    // set pin as digital output (can be at 0V or 3.3V depending on the program)
  digitalWrite(LED_PIN,LOW);  // set pin at 0V output
}

void loop() {
  digitalWrite(LED_PIN,HIGH); // set LED pin at 3.3V (LED ON)
  delay(500);
  digitalWrite(LED_PIN,LOW);  // set LED pin at 0V (LED OFF)
  delay(500);
}
```

If your code works well, then your LED should be blinking at 1Hz.

## 2. Serial communications
Learn how to communicate the development board with your computer by a serial channel.

### Wiring
If you're using the ESP32 development board it is not necesario any other wiring but the USB cable.

### Program

```
/*
 * Serial communication test!
 * --------------------------
 * 
 * This sketch show you how to enable and transmit text
 * by serial port to your computer.
 * 
 * you can use and modify this code under your own responsability
 * 
 * by Adrian Gallardo, Cristian Orrego, CEAZA
 * March 2024.
 */

void setup() {
  // this code runs only one time when the program starts
  
  delay(100);   // avoid random cpu crash at beginning of the program.

  Serial.begin(115200);   // enable serial communication with computer at 115200 Baud
  Serial.println("Board serial COM Test!");

}

void loop() {
  // put your main code here, to run repeatedly:

}
```



## 3. Temperature sensor
You can also connect differents kind of sensors to your develompent borad. On this workshop we will connect a digital temperature sensor model DS18B20, wich is factory calibrated and only require a pull-up resistor as esternal componnents.

### Wiring
To simplify the wiring, on this workshop we have replaced the pull-up resistor by a module with re resistor on it.

Sometimes the sensor's data wire is withe and some times is yellow. In both cases it's the same funcion.

For this experience we will connect the data wire to GPIO16 pin of the development board. This pin sometimes is also marked as RX2.

The wiring should be as shown in below picture.

![ESP32-DS18B20_bb](https://github.com/Adruino/ESP32_Workshop/assets/11098370/764cedb0-9c3c-4237-b49e-d89713811494)

### Program
On this example we will start using external libraries, such `OneWire.h` and `DallasTemperature.h`. So please make sure you have instaled those libraries before compile the code.

```
/*
 * DS18B20 / 1-Wire digital temperature sensor Test!
 * 
 * This scketch show how to get temperature data from a DS18B20 sensor connected to the microcontroller.
 * 
 * You can use and modify this program under your own responsability
 * 
 * by Adrian Gallardo, Cristian Orrego
 * CEAZA
 * 
 * May 2024
 */
#include <OneWire.h>              // Communication protocol (1-Wire) used by the sensor
#include <DallasTemperature.h>    // Temperature sensor controller library

const int oneWireBus = 16;     // GPIO where the DS18B20 is connected to

OneWire oneWire(oneWireBus);  // Setup a oneWire instance to communicate with any OneWire devices
DallasTemperature sensors(&oneWire);  // Pass our oneWire reference to Dallas Temperature sensor 



void setup() {
  delay(100);   // to avoid initial random crash on ESP32 microontroller
  
  Serial.begin(115200);
  while(!Serial){}
  Serial.println("\nDS-18B20 Temperature Sensor Test!");
  Serial.println("----------------------------------\n");

  // Start the DS18B20 sensor
  sensors.begin();
}



void loop() {
  sensors.requestTemperatures();  // Get data from sensor
  
  float temperatureC = sensors.getTempCByIndex(0);    // put celsius temperature data on temperatureC variable
  
  Serial.print(temperatureC);     // Show temperature value by serial
  Serial.println("*C");
  
  delay(5000);                    // wait 5 seg. 

  // and start again the loop...
}
```

After compile this code and uploaded to the  microntroller, you sould see the temperature deta in °C updates every 5 seconds.


## 4. OLED display module
For previus experience. If you do not have acces to a  computer, the you will not be able to see the temperature data. In those cases a small and simple display its enougth to solve that challenge.


### Wiring

### Program

## 5. WiFi connections

### Wiring

### Program

## 6. IoT device

### Wiring

### Program





