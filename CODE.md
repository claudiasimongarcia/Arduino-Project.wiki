First of all, we have been developing a code, that finally has change several things. This first one is though in the first idea, for the glove.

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



This is our final code to of our project: 