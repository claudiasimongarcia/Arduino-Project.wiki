To start experimenting with the different components, we have been testing some of them separately:

**PULSE SENSOR:**
It essentially combines a simple optical heart rate sensor with amplification and noise cancellation circuitry making it fast and easy to get reliable pulse readings. 

>This is how it works, reads the light process it. With this parameters, determines the pulse.

![how it works](https://github.com/claudiasimongarcia/Arduino-Project/blob/master/sensor-principle.jpg)

>Connect the sensor’s power supply pins to the arduino board supply pin:

Pulse sensor pin - Arduino pin
# 
       -             Gnd pin
       +             3.5v pin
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
# 
**TOUCH SENSOR STRIP:**

Detect where someone touches along a stip. As your finger moves up and down the strip, the resistance changes, just like a regular potentiometer.

>Connect the sensor’s power supply pins to the arduino board supply pin:

Touch sensor pin - Arduino pin
# 
       -            Gnd pin
       s            Arduino A0 (analog input 0)
       +            5v pin

Below you can read the code we have used to try the Pulse Sensor: 

```java
int potPin = 2;    // select the input pin for the potentiometer
int ledPin = 13;   // select the pin for the LED
int val = 0;       // variable to store the value coming from the sensor

void setup() {
  pinMode(ledPin, OUTPUT);  // declare the ledPin as an OUTPUT
}

void loop() {
  val = analogRead(potPin);    // read the value from the sensor
  digitalWrite(ledPin, HIGH);  // turn the ledPin on
  delay(val);                  // stop the program for some time
  digitalWrite(ledPin, LOW);   // turn the ledPin off
  delay(val);                  // stop the program for some time
}
```

# 
**DFPLAYER:**
In order to play mp3 files with Arduino we have incorporated a module with a simplified output directly to the earphones. Also you can add buttons and other devices to control it.

>This is an image of all the pins that the module has. In our case we just have used: the DAC_R, DAC_I to connect the earphones; the gnd, the VCC as the input voltage to connect it to the 5 volts arduino pin, RX and TX which are the serial output pins and the busy.

![how it works](https://github.com/claudiasimongarcia/Arduino-Project/blob/master/550px-Miniplayer_pin_map.png)

- To run the mp3 is necessary to downloaded the library. 
- To save the mp3 files in the SD card, you have to create a mp3 folder and save the files there with this codification: "0001.mp3".

Below you can read the code we have used to try the DFPlayer: 

```java
 //This example shows the basic function of library for DFPlayer.
 // reference: By [Angelo qiao]

#include "Arduino.h"
#include "SoftwareSerial.h"
#include "DFRobotDFPlayerMini.h"

SoftwareSerial mySoftwareSerial(10, 11); // RX, TX
DFRobotDFPlayerMini myDFPlayer;
void printDetail(uint8_t type, int value);

void setup()
{
  mySoftwareSerial.begin(9600);
  Serial.begin(115200);
  
  Serial.println();
  Serial.println(F("DFRobot DFPlayer Mini Demo"));
  Serial.println(F("Initializing DFPlayer ... (May take 3~5 seconds)"));
  
  if (!myDFPlayer.begin(mySoftwareSerial)) {  //Use softwareSerial to communicate with mp3.
    Serial.println(F("Unable to begin:"));
    Serial.println(F("1.Please recheck the connection!"));
    Serial.println(F("2.Please insert the SD card!"));
    while(true);
  }
  Serial.println(F("DFPlayer Mini online."));
  
  myDFPlayer.volume(10);  //Set volume value. From 0 to 30
  myDFPlayer.play(1);  //Play the first mp3
}

void loop()
{
  static unsigned long timer = millis();
  
  if (millis() - timer > 3000) {
    timer = millis();
    myDFPlayer.next();  //Play next mp3 every 3 second.
  }
  
  if (myDFPlayer.available()) {
    printDetail(myDFPlayer.readType(), myDFPlayer.read()); //Print the detail message from DFPlayer to handle different errors and states.
  }
}
```