# Welcome to the reflow maker wiki!
You can use any type of small oven as long as it works, the followings are some thoughts regrading using bread machine 

version 0.1

## The design concern of upcycling bread machine 
I use a broken sunbeam 4810, rated 570w in 120v

### advantage: 
* Cheap
* Sustainable: We do upcycle!
* More freedom to convert than using kitchen oven
* It is more efficient to make hot air circulate from the top (as )

### disadvantage: 
small working area: ~ 15*15 cm, but should be big enough for smaller projects

## active air flow control

need two types of circulation:
* keep the tempurature of hot air evenly distributed during heating (close circulation) 
* feeding cold air/ pulling hot air out during cooling (open circulation) 

fan * 3 
* one for [outtake](https://goo.gl/photos/fR2cHgUMWjkoFeHk6) open
  circulation when cooling, suck hot air out using a external PC fan 
* one for [intake](https://goo.gl/photos/CefxLLm4Aiqv3Z8M8) blow cool air to the surrounding of oven
* possible [conversion for fan at bottom] (https://goo.gl/photos/NPswD8jhQebaWNHw7) for evenly distribution during the heating, it is better to use a metal fan (can be [recycled from a broken blender] (https://goo.gl/photos/aNJ3NRQtstd2vkqt5)

[Adafruit motor shield v1.2] (https://learn.adafruit.com/adafruit-motor-shield/overview) (up to 4 DC motors) designed to provide up to 600 mA per motor, with 1.2A peak current, 4.5V to 25V

## reflow tray
this one has a very nice design of 3 points [wok holder] (https://goo.gl/photos/y8CbSC88okQ69Ba48), one point of them
is served as well as [the inlet detection](https://goo.gl/photos/NhbGBMDcqNxTki968)

## PID control
~260C? (>250C)

* MAX31855 Module  + K Type Thermocouple Temperature Sensor
* reuse the one in bread maker, or SSR module. e.g., Grove - Relay

## Hardware UI
It is possible to reuse [the old 4 layers UI](https://goo.gl/photos/5UmXFPw5oheJLNh56) or use a new one. E,g, [Sharp ® Memory LCD BoosterPack](http://www.ti.com/tool/430BOOST-SHARP96) or 4 Digit LED Display Module (e.g. TM1637)

## Wireless Communication services
* set up AP mode http server for any client to connect (only one device at a time) 
* (second stage ) send message (email or MQTT) to a remotre site

## hardware 
### part list
* MCU: MSP-EXP430F5529LP LaunchPad or Arduino (ATMEGA MCU)
* Wifi: SimpleLink Wi-Fi CC3100 BoosterPack, just becuase there is a spare one I can use freely.
  (However, ESP8266 or other similar one could be easier and cheaper for most of poeple)
* temprature sensing: MAX31855 Module(ebay ~$2.85) + 3.3ft(1Meter) K-Type Thermocouple Temperature Sensor (ebay ~$0.74)
* fan motor driver: adafruit motor shield v1.2  ebay (~$1.73)
* 3x at least 6v fans (required by adafruit motor shield) can recycle from old PC (12v fan)
* 110V -> 5V step down DC-> DC module, (e,g, any extra moden cell phone charger)
the total cost could be under $10.

### wiring

#### power
need to get 6v from oeven to motor shield 
and 5v-12v to Arduino

#### wifi CC3100
SPI_CLK 
MISO - Master In Slave Out SPI line
MOSI -
CS

#### sensor

#### motor
ref 
* https://learn.adafruit.com/adafruit-motor-shield/library-install
* [Understanding the Adafruit Motor Shield Library] (https://docs.google.com/document/d/1OdGS0QHKCdbrbAs_x62gmfSx_UdUPFPgZjwZnVDVHDg/preview)
need to modify AFMotor.h
 
USED for DC motor (arduino uno PWM on 3,5,6,9,10,11, so we should wire to MSP430's PWM pins
p2.0, p2.4, p2.5, p1.4, p1.5)
Digital pin 11: DC Motor #1 / p2.4
Digital pin 3: DC Motor #2 / p2.5
Digital pin 5: DC Motor #3 / p1.4
Digital pin 6: DC Motor #4 / p1.5
Digital pin 4, 7, 8 and 12 are used to drive the DC/Stepper motors via the 74HC595 serial-to-parallel latch

D3-8, 11-12
```
Available if DC motor
Digital pin 2, (9,10) 13
All 6 analog input pins are available. They can also be used as digital pins (pins #14 thru 19)

// Arduino pin names for interface to 74HCT595 latch
#define MOTORLATCH 12
#define MOTORCLK 4
#define MOTORENABLE 7
#define MOTORDATA 8
 
```

## software
* the library for using the MAX667 ADC for the thermocouple https://github.com/adafruit/MAX6675-library
* wifi

## Making a stencil
Can use Laser cut or 
[DIY home-made SMT metal stencil - the definitive tutorial](https://www.youtube.com/watch?v=JWUJtmgh55M)
using HCl + H2O2 ( 1:3)
* HCI can be purchased at wareware store such as Homedepot/Lowes (serach keyword by "Muriatic Acid") such as ""Crown" Muriatic Acid / "Clean Shot" Drain Opener Virgin Sulfuric Acid.
* pitch in 0603 or 0.65mm and up should be fine
