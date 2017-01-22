# Welcome to the reflow maker wiki!
You can use any type of small oven as long as it works, the followings are some thoughts regrading using bread machine 

## The design concern of upcycling bread machine 
I use  a broken sunbeam 4810, rated 570w in 120v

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
* feeding cold air/pull hot air out during cooling

fan * 3 
* one for [outtake](https://goo.gl/photos/fR2cHgUMWjkoFeHk6) open
  circulation when cooling, suck hot air out using a external PC fan 
* one for [intake](https://goo.gl/photos/CefxLLm4Aiqv3Z8M8) blow cool air to the surrounding of oven
* possible [conversion for fan at bottom] (https://goo.gl/photos/NPswD8jhQebaWNHw7), it is better to use a metal fan
  (metal fan can be recycled from a broken blender)

## reflow tray
this one has a very nice design of 3 points [wok holder] (https://goo.gl/photos/y8CbSC88okQ69Ba48), one point of them
is served as well as [the inlet detection](https://goo.gl/photos/NhbGBMDcqNxTki968)

## PID control
* reuse the one in bread maker, or SSR module. e.g., Grove - Relay
* MAX31855 Module(ebay $2.85)  + K Type Thermocouple Temperature Sensor
* 110V -> 5V step down DC-> DC module, (e,g, any extra moden cell
  phone charger)
* TI MSP430 or Arduino (ATMEGA MCU)

## Hardware UI
It is possible to reuse [the old UI](https://goo.gl/photos/5UmXFPw5oheJLNh56) or use a new one 
E,g, TI launchpad + [Sharp ® Memory LCD BoosterPack](http://www.ti.com/tool/430BOOST-SHARP96) or
Arduino +
* 4 Digit LED Display Module (e.g. TM1637)
* two buttons (recycling from an broken PC)

### Wireless Communication
send message (email or MQTT) to a remotre site
* MTK LinkIt Connect 7681
* ESP8266
do not just compare the cost between Arduino Uno  or Arduino Pro Mini Board, but do considering adding the wifi or just use USB to send notification

# Making a stencil
Can use Laser cut or 
[DIY home-made SMT metal stencil - the definitive tutorial](https://www.youtube.com/watch?v=JWUJtmgh55M)
using HCl + H2O2 ( 1:3)
* HCI can be purchased at wareware store such as Homedepot/Lowes (serach keyword by "Muriatic Acid") such as ""Crown" Muriatic Acid / "Clean Shot" Drain Opener Virgin Sulfuric Acid.
* pitch in 0603 or 0.65mm and up should be fine
