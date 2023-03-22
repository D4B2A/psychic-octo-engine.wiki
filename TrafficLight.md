# Traffic Light
Traffic Light is an example sketch for a programming task in NWT.

It features:
* automatic masking
* automatic multiplexing
* automatic phaseshifting
* switch button interrupt
## Automatic Masking
The microcontroller on the Arduino Uno is a ATMega328-P. This microcontroller as three digital IO Ports:
* Port B
* Port C
* Port D
### Port B
Port B can be used as general I/O Port but only the bits 0-5 are connected on the Arduino Uno. Apart from beeing used as general I/O Ports, functions can be alternated:
* PC0 => ICP1/CLKO/PCINT0
* PC1 => OC1A/PCINT1
* PC2 => SS/OC1B/PCINT2
* PC3 => MOSI/OC2A/PCINT3
* PC4 => MISO/PCINT4
* PC5 => SCK/PCINT5

***
* ICP1 => Timer/Counter1 Input Capture Input
* CLKO => Divided System Clock Output
* PCINT0 => Pin Change Interrupt 0
* OC1A => Timer/Counter 1 Output Compare Match A Output
* PCINT1 => Pin Change Interrupt 1
*