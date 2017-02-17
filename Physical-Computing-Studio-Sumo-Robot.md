# What
This project was for our physical computing studio class at Carnegie Mellon University. The goal was to make two sumo robots capable of battling each other. For extra experience, we were allowed to attempt to control the robots using wireless remotes. 

# Parts
We were provided some basic material (aruino uno, DC motors, wheels), but the rest was up to us. 
![](https://lh3.googleusercontent.com/4bOgD-CRUPLuxkRdRoqgH-1dnZ-OvfSjtO1mVvbWs1J5tCXeFl0uD8b-migfewq5GbPi7ydNIZ22vPg=w1920-h943)


We used:
2 Arduino Uno's 
2 DC motors
2 nrf24l01 transceivers
1 Breadboard
1 Joystick (x and y analogue potentiometer)
L293n H-bridge

We made the body out of a 3D printed arduino mount and some laser-cut acrylic, but you can really make any form you want. 

# Process
At first, we simply tried to get the parts to perform as we needed. We needed to control forward and reverse motion on each motor, and we wanted to do this using a quadruple half h driver. 
![](http://www.piccircuit.com/shop/479-thickbox/l293d-quadruple-half-h-drivers.jpg)
We got this working and started piecing the robot body together. 
![](https://lh6.googleusercontent.com/ct3FLmKfapdgh5DX0s_LmL9gHXX8SdrxdwKemkJCIDc4RLzd8fUOAJ69bPuVgfQiwnloseGaiohCucU=w1920-h943)
# REMOTE

The remote was developed separately and went through a more difficult process. We first tried to control analogue readout from an xy potentiometer (joystick) using an arduino teensy 2.0. This proved difficult because most people used arduino nanos for this function, and wiring diagrams became hard to adapt, especially with no pinout. We did manage to receive an analogue read signal from the joystick:
![https://lh6.googleusercontent.com/hXi4NNIr2mT2FV1c_rHWOyBBFUk_SnulrcMaIJ1ReQ2Wlu2hsQmO64GL4eGmDbuSBvnG4thuBfHZOp8=w1920-h1080-n-k](https://lh6.googleusercontent.com/hXi4NNIr2mT2FV1c_rHWOyBBFUk_SnulrcMaIJ1ReQ2Wlu2hsQmO64GL4eGmDbuSBvnG4thuBfHZOp8=w1920-h1080-n-k)


The teensy proved just too difficult, and we tried sending and receiving multiple communication packets between the transceivers. 
![](https://lh6.googleusercontent.com/t0-XpeoU_dGq7EuPI_vSMC82sZNizu_zdGGfcM3vZl1vaIqghPHxBpyrWsd-eCceuMKNqV37eSXiovU=w1920-h943)

Eventually, we realized that we could just use another arduino uno and wire the joystick and transceivers directly into it. 

The most difficult part by far was getting the NRF24l01 transceivers to work. We first downloaded the library for the part and imported them in every code we tried to upload. After multiple failed attempts, we opened the "getting started" folder in the nrf24l01 master library. This was a valuable resource, but we could still not confirm communication between the sending and receiving transceivers. 

We searched the internet and found Ryan Kolk's wireless, arduino tank: https://www.instructables.com/id/Wireless-Arduino-Controlled-Tank-nRF24L01/

The code they used to run their tank was enough for us to run out robot, and we wouldn't have been able to do this without their instructable.
# CODE
## Remote
```
/*
 * If you use the serial monitor for debugging remember to ster the baud rate to 115200.
 * The modules are set to only one-way communication. That means that the controller can only transmit and the tank can only receive.
 * If you wish to change this for two-way communication there is plenty of documentation to do so on the internet and in examples.
 * 
 * This program reads the analog input of the joystick and sends it in packets to te tank.
 */
#include <SPI.h>  
#include "RF24.h"

RF24 myRadio (7, 8);
byte addresses[][6] = {"0"};

struct package
{
  int X=1;
  int Y=1;
};


typedef struct package Package;
Package data;


void setup()
{
  Serial.begin(115200);
  delay(100);
  myRadio.begin();  
  myRadio.setChannel(115); 
  myRadio.setPALevel(RF24_PA_MIN);
  myRadio.setDataRate( RF24_250KBPS ) ; 
  myRadio.openWritingPipe( addresses[0]);
  delay(100);
}

void loop()
{
 
  myRadio.write(&data, sizeof(data)); 

  Serial.print("X:");
  Serial.print(data.X);
  Serial.print("    Y");
  Serial.println(data.Y);
  data.X = analogRead(A0);
  data.Y = analogRead(A1);
  delay(100);
}
```
## Robot
```
/*
 * If you use the serial monitor for debugging remember to ster the baud rate to 115200.
 * The modules are set to only one-way communication. That means that the controller can only transmit and the tank can only receive.
 * If you wish to change this for two-way communication there is plenty of documentation to do so on the internet and in examples.
 * 
 * This program receives the X and Y values and processes it into movement.
 */
#include <SPI.h>  
#include "RF24.h" 

RF24 myRadio (7, 8); 
struct package
{
  int X=512;
  int Y=512;
};

byte addresses[][6] = {"0"}; 
int OUT1 = 5;
int OUT2 = 6;
int OUT3 = 9;
int OUT4 = 10;


typedef struct package Package;
Package data;

void setup() 
{
  Serial.begin(115200);
  delay(1000);

  myRadio.begin(); 
  myRadio.setChannel(115); 
  myRadio.setPALevel(RF24_PA_MAX);
  myRadio.setDataRate( RF24_250KBPS ) ; 
  myRadio.openReadingPipe(1, addresses[0]);
  myRadio.startListening();
  pinMode(OUT1, OUTPUT);
  pinMode(OUT2, OUTPUT);
  pinMode(OUT3, OUTPUT);
  pinMode(OUT4, OUTPUT);
  analogWrite(OUT1, 0);
  analogWrite(OUT2, 0);
  analogWrite(OUT3, 0);
  analogWrite(OUT4, 0);
}


void loop()  
{
  if ( myRadio.available()) 
  {
    while (myRadio.available())
    {
      myRadio.read( &data, sizeof(data) );
    }
    Serial.print("X:");
    Serial.print(data.X);
    Serial.print("      Y");
    Serial.println(data.Y);
    int X = data.X;
    int Y = data.Y;
    int foward = map(X,524,1024,0,255);
    int backward = map(X,500,0,0,255);
    int right = map(Y,524,1024,0,255);
    int left = map(Y,500,0,0,255);
    if(X > 524 && Y < 524 && Y > 500){
      analogWrite(OUT3, foward);
      analogWrite(OUT4, 0);
      analogWrite(OUT1, foward);
      analogWrite(OUT2, 0);
    }else if(X < 500 && Y < 524 && Y > 500){
      analogWrite(OUT4, backward);
      analogWrite(OUT3, 0);
      analogWrite(OUT2, backward);
      analogWrite(OUT1, 0);
    }else if(X < 524 && X > 500 && Y < 524 && Y > 500){
      analogWrite(OUT4, 0);
      analogWrite(OUT3, 0);
      analogWrite(OUT2, 0);
      analogWrite(OUT1, 0);
    }else if(X < 524 && X > 500 && Y < 500){
      analogWrite(OUT4, 0);
      analogWrite(OUT3, left);
      analogWrite(OUT2, left);
      analogWrite(OUT1, 0);
    }else if(X < 524 && X > 500 && Y > 524){
      analogWrite(OUT4, right);
      analogWrite(OUT3, 0);
      analogWrite(OUT2, 0);
      analogWrite(OUT1, right);
    }else if(X > 524 && Y < 500){
      analogWrite(OUT3, foward);
      analogWrite(OUT4, 0);
      analogWrite(OUT1, foward-right);
      analogWrite(OUT2, 0);
    }else if(X > 524 && Y > 524){
      analogWrite(OUT3, foward-left);
      analogWrite(OUT4, 0);
      analogWrite(OUT1, foward);
      analogWrite(OUT2, 0);
    }else if(X < 500 && Y > 524){
      analogWrite(OUT4, backward);
      analogWrite(OUT3, 0);
      analogWrite(OUT2, backward-right);
      analogWrite(OUT1, 0);
    }else if(X < 500 && Y < 500){
      analogWrite(OUT4, backward-left);
      analogWrite(OUT3, 0);
      analogWrite(OUT2, backward);
      analogWrite(OUT1, 0);
    }
    
  }

}
```
This project was a terrific crash course in basic motion control through arduinos and in physical computing practices in general. Our finished products are below.
![](https://lh6.googleusercontent.com/Nl98AD2mBb6FveGpgTCTpzjWKDDeLyWs6I1uROuXfIwq5r7Cbb0kt2BtqrAEnh3hBVm-8h0gsf6-GZU=w1920-h943)
![](https://lh6.googleusercontent.com/dCG741_A_UIQ2a3lDDC1tAZkODZrCSfLGeTO99b1qjDefkkogI9Fc9iYcblXDxfYOLLsdk21G9jKReM=w1920-h943)

![](https://lh4.googleusercontent.com/9IuBC9h_e9B8mQ07K3Twly-2rbr2cXyeMOYsIN6f66N59MYd5_5mQ3d0EaVkauijrqoPcfRKD2qx-Kw=w1920-h943)

![](https://lh4.googleusercontent.com/BU8w5cBv99y5KzE5_vhVZxjF4gVp5DF2DK-Njf6GzsZwADMwCp87IFojn5UBGREdzhSU9WMGf28EQ28=w1920-h943)





