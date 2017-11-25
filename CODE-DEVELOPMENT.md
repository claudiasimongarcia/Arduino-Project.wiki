To start experimenting with the different components, we have been testing some of them separately:

**PULSE SENSOR:**
It essentially combines a simple optical heart rate sensor with amplification and noise cancellation circuitry making it fast and easy to get reliable pulse readings. This is how it works, reads the light process it. With this parameters, determines the pulse.

![how it works](https://github.com/claudiasimongarcia/Arduino-Project/blob/master/sensor-principle.jpg)

Connect the sensor’s power supply pins to the arduino board supply pin:

Pulse sensor pin - Arduino pin
#
       -             Gnd pint
       +             5v pint
       s             Arduino A0 (analog input 0)

Below you can read the code we have used to try the Pulse Sensor: 

```java
int x; // Declare a variable

void setup() {
  pinMode (A0, INPUT); // Pulse Sensor purple wire connected to analog pin 0, is an INPUT
  Serial.begin(9600);
}

void loop() {
   x = analogRead(A0); //Read the values from the Pulse Sensor
  delay(1000);
  Serial.println(x);
}
```

**TOUCH SENSOR STRIP:**


**DfPLAYER:**
In order to play mp3 files with Arduino we have incorporated a module with a simplified output directly to the earphones. Also you can add buttons and other devices to control it.

This is an image of all the pins that the module has. In our case we just have used: the DAC_R, DAC_I to connect the earphones; the gnd, the VCC as the input voltage to connect it to the 5 volts arduino pin, RX and TX which are the serial output pins and the busy.

- To run the mp3 is necessary to downloaded the library. 
- To save the mp3 files in the SD card, you have to create a mp3 folder and save the files there with this codification: "0001.mp3".

Below you can read the code we have used to try the DfPlayer: 



