# What
This project was for our physical computing studio class at Carnegie Mellon University. The goal was to make two sumo robots capable of battling each other. For extra experience, we were allowed to attempt to control the robots using wireless remotes. 

# Parts
We were provided some basic material (aruino uno, DC motors, wheels), but the rest was up to us. 
![](https://drive.google.com/open?id=0BzZDrMmOMgNIYmNpUmQwRGYyU3c)
https://lh3.googleusercontent.com/4bOgD-CRUPLuxkRdRoqgH-1dnZ-OvfSjtO1mVvbWs1J5tCXeFl0uD8b-migfewq5GbPi7ydNIZ22vPg=w1920-h943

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

The remote was developed separately and went through a more difficult process. We first tried to control analogue readout from an xy potentiometer (joystick) using an arduino teensy 2.0. This proved difficult because most people used arduino nanos for this function, and wiring diagrams became hard to adapt, especially with no pinout. We did manage to receive an analogue read signal from the joystick:

![](https://drive.google.com/open?id=0BzZDrMmOMgNIMDQ2ZTJHUkRVeUE)

Eventually, we realized that we could just use another arduino uno and wire the joystick and transceivers directly into it. 

The most difficult part by far was getting the NRF24l01 transceivers to work. We first downloaded the library for the part and imported them in every code we tried to upload




