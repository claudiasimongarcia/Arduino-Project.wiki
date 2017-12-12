First of all, we have been developing a code, that finally has change several things. This first one is though in the _first idea, for the glove_.

```java

#include <TMRpcm.h>
#include <SPI.h>
#include <SD.h>
#define pinSD 4 //pin of the SD card

int button = 3;//boton ON
int led = 5;//led ON
int vol = 0;//potentiometer A0
int volPot;
int pulse = 1;//pulsometer pin A1
int jack = 2;//audio jack pin A2
int p; //pulse variable
int function[] = {6, 7, 8}; //button funtions rewind, play/pasue, advance

//state
boolean state = false;

//song
int song;
String songName;

//Play/pause
boolean musicON = false;

//Audio
TMRpcm Audio;


void setup() {
  //vel. comunication arduino PC
  Serial.begin(9600);
  //declaration types of pins
  pinMode(button,INPUT_PULLUP);
  pinMode(led,OUTPUT);
  pinMode(vol,INPUT);
  pinMode(pulse,INPUT);
  pinMode(function[0],INPUT_PULLUP);//rewind
  pinMode(function[1],INPUT_PULLUP);//play
  pinMode(function[2],INPUT_PULLUP);//advance
  pinMode(jack,INPUT);//audio jack 
}

void loop() {
  volFunction();
  ON();//funciton to turn on the program
  OFF();//function to turn off the program
}

void ON(){
  //start the program pressing the button
  if(digitalRead(button)==LOW && !state){
    digitalWrite(led,255);
    while(digitalRead(button)==LOW);
    state = true; 
  }
  if (state){
    if(digitalRead(function[1])==LOW && !musicON){//play button when the music is paused
      musicON = true;
      while(digitalRead(function[1])==LOW);
    }
    else if(digitalRead(function[1])==LOW && musicON){//play button when the music is play = pause the music
      musicON = false;
      while(digitalRead(function[1])==LOW);
    }
    
    
    if(digitalRead(function[0])==LOW && musicON){//rewind when the music is playing
      pulseFunction();
      song--;
      while(digitalRead(function[0])==LOW);
    }
    
    if(digitalRead(function[2])==LOW && musicON){//advance when the music is playing
      pulseFunction();
      song++;
      while(digitalRead(function[2])==LOW);
    }
    
    if(analogRead(vol) && musicON){//volume when the the music is playing
      Audio.setVolume(volPot);
    }
    

    songName = String(song);//pass from an integer to a string
    
    //play or pause music
    if(musicON){
      Audio.play("songName.wav");
    }
    else if(!musicON){
      Audio.pause();
    }
  }
}

void OFF(){
  if (digitalRead(button)==HIGH && state){
    state = false;
    digitalWrite(led,0);
    while(digitalRead(button)==HIGH);  
  }
}

void pulseFunction(){
  p = analogRead(pulse);//saveing value pulse
 
  //select type of music
  if(p<70){
    song = int(random(0000,0010));//number of song randomlly
  }
  else if(70<=p<=100){
    song= int(random(0011,0020));
  }
  else if(p>100){
    song=int(random(0021,0030));
  }
}

void volFunction(){
  volPot = analogRead(vol);
  volPot = map(volPot,0,1023,0,7);
  
}
```


After thinking about other types of interactions, we have developed a new code modifying details of the previous one. The final result has been the design of an mp3 and, the most important detail, all its functions are through a button.
This is the **final code** for our project: 

```java

/*MUN MP3
An MP3 that reads the pulse of the user. Depending on the pulse,
the mp3 will play different song. If the user, is        
running, will detect a high pulse and will play a hitter song. 

  The circuit:
      Arduino Nano
      Pulse sensor
      Touch sensor strip
      DfPlayer Mini Mp3 + SD
      Jack
      1 button

  Created 12 December 2017
  By Sandro del Val and Claudia Simon
  This example code is in the public domain.
*/

/*
Reference:
DFPlayer - A Mini MP3 Player For Arduino
 <https://www.dfrobot.com/index.php?route=product/product&product_id=1121>
 By [Angelo qiao](Angelo.qiao@dfrobot.com)
*/

// 3 libraries to make the Dfplayer able to work
#include "Arduino.h"
#include "SoftwareSerial.h"
#include "DFRobotDFPlayerMini.h"

SoftwareSerial mySoftwareSerial(10, 11); // RX, TX
DFRobotDFPlayerMini myDFPlayer;

// declar the button pin
int b = 4;//botton ON OFF

//count button for how many times it has been press
int count = 0;

//millis, counting the seconds at the time the button has been press
unsigned long before_on;
unsigned long before_functions;
unsigned long time_functions;

//checking change song variable
boolean change_song = false;

//button first time pressed
int b_pressed = 0;

//pulse declaration analog in
int pulse_pin = 0;
int p;

//state variable (turn on or off)
boolean state = false;

//declare volume pin
int volume_pin = 1;
//volume variable
int v[20];
int volume_change = 0;
int v_final;

//music declaration
int song;

//state DFPlayer
int busyDFPlayer = 8;
boolean busy;

void setup()
{
  mySoftwareSerial.begin(9600);
  Serial.begin(115200);

  if (!myDFPlayer.begin(mySoftwareSerial)) {  //Use softwareSerial to communicate with mp3.
    Serial.println(F("placa conectada"));
    while (true);
  }

  //button pins declarations
  pinMode(b, INPUT_PULLUP);

  //pulse pin
  pinMode(pulse_pin, INPUT);

  //volume pin
  pinMode(volume_pin, INPUT);

  //DFPlayer display state busy
  pinMode(busyDFPlayer, INPUT);

  //Set volume value. From 0 to 30
  myDFPlayer.volume(v[5]);  
}

void loop() {
  if (!state) { //state of arduino is off
    off();//enter to the function off
  }
  else if (state) { //state of arduino is on
    on();//enter to the function on
  }
}

// function to turn off the mp3
void off() {
  button_press(); // fuction button
  myDFPlayer.pause(); 
  delay(200);
}

// function to turn on the mp3
void on() {
  busy = digitalRead(busyDFPlayer); // read if the busy is on
  button_press(); // function button
  vol(); // function volume
  if (busy == true) {     //if its true, the Display is off
    p = detect_pulse();   // number of the user pulse
    song = select_song();  // number of the song selected
    myDFPlayer.play(song);  // play the song
    delay(200);
  }
  else {
    functions();
  }
}

// 
int detect_pulse() {
  p = analogRead(pulse_pin);  // read the user pulse
  delay(200);
  return p;
}

// function to select the song, depending on the pulse
int select_song() {
  if (p < 50) {         // if is under 50, play relax songs
    song = int(random(1, 10));
  }
  else if (50 <= p && p < 70) {   // if is between 50 and 70, play regular songs
    song = int(random(11, 20));
  }
  else if (p >= 70) {
    song = int(random(21, 30));    // if is up 70, play hit songs
  }
  Serial.println("Pulsation :");
  Serial.println(p);
  Serial.println("Song number :");
  Serial.println(song);
  delay(200);
  Serial.println("Volumen");
  Serial.println(v[5]);
  return song;
}

// function to change song
void functions() {
  button_press();
  if (change_song) { // if the button is press, change the song, read the pulse number, select the song and play
    p = detect_pulse();
    song = select_song();
    myDFPlayer.play(song);
    change_song = false;  // change the song state to false
    delay(200);
  }
}


// function to read if the button is press
void button_press() {
  if (!digitalRead(b)) {
    if (b_pressed == 0) {
      before_on = millis(); // start counting the seconds that is been press for the first time
      before_functions = millis(); // start counting the seconds for the functions
      b_pressed = 1; // detect it has been press 1 time
      Serial.println("pressed");
      Serial.println(b_pressed);
      delay(50);
    }

    while (!digitalRead(b)) {
      if (millis() - before_on > 1000) {  // if the button is press more than 2 seconds, the mp3 will turn on, and the same to turn off
        if (state) state = false;
        else state = true;
        b_pressed = 0;  
      }
    }

  }

  // detect how many times it has been pressed for 1 second
  while (0 < (millis() - before_functions) && (millis() - before_functions) < 1000 && state) {
    Serial.println("estas dentro");
    if (count != 2) count = 1;
    if (!digitalRead(b)) {
      count = 2;
      Serial.println("count");
      Serial.println(count);
      while (!digitalRead);
      delay(50);
    }
    while (!digitalRead);
    delay(100);
  }

  // if is press one time, change to the next song
  if ( count == 1) {
    myDFPlayer.next();
    change_song = true;
    Serial.println("next");
    Serial.println(count);
    delay(300);
  }

  // if is press two times, change to the previous song
  else if (count == 2) {
    myDFPlayer.previous();
    change_song = true;
    Serial.println("prev");
    Serial.println(count);
    delay(300);
  }

  // if it hasen't been press during the time, nothing
  else {
    count = 0;
    b_pressed = 0;
  }

  // if the song has change, start again the count
  if (change_song == true) {
    count = 0;
    b_pressed = 0;
  }

}

// function for the volume
void vol() {
  for (int i = 0; i < 20; i++) {  // read under 20 values
    v[i] = analogRead(volume_pin);
    if (v[i]==v[i-1]) { // if the value of the now and the value of before are equal, add 1 for the volume change
      volume_change++;
      delay(200);
    }
  }

  // if the 20 values are the same, change the volume and keep it
  if (volume_change>=19) {
    v_final = map(v[5], 0, 1023, 0, 30); //ajust values
    myDFPlayer.volume(v_final);
    Serial.println("volumen final");
    Serial.println(v_final);
    volume_change = 0; // after changing, start again the count
    delay(200);
  }

}

```