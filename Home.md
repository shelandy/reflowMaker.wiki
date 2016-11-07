# Welcome to the reflow Oven wiki!
You can use any type of small oven as long as it works, the followings are some thoughts regrading using bread machine 

# The design concern of upcycling bread machine 
I use  a broken sunbeam 4810, rated 570w in 120v

### advantage: 
* cheap
* sustainable: We do upcycle!
* more freedom to convert than using kitchen oven

### disadvantage: 
small working area: ~ `5*15 cm, but should be big enough for smaller projects   
   
## air flow 
fan * 2 
* one for [outtake](https://goo.gl/photos/fR2cHgUMWjkoFeHk6)
* one for intake [intake](https://goo.gl/photos/CefxLLm4Aiqv3Z8M8)
* possible [conversion for fan at bottom] (https://goo.gl/photos/NPswD8jhQebaWNHw7)

## reflow tray
this one has a very nice design of 3 pint [wok holder] (https://goo.gl/photos/y8CbSC88okQ69Ba48), one point of them
is serve as well as [the inlet detection](https://goo.gl/photos/NhbGBMDcqNxTki968)

## PID control
* SSR module. e.g., Grove - Relay
* MAX6675 Module + K Type Thermocouple Temperature Sensor
* 110V -> 5V step down DC-> DC module, e,g, any extra cell phone charger)

## UI
it is possible to reuse [the old UI](https://goo.gl/photos/5UmXFPw5oheJLNh56)
* 4 Digit LED Display Module (e.g. TM1637)
* two buttons (recycling from an broken PC)

### wireless communication
do not just compare the cost between Arduino Uno  or Arduino Pro Mini Board, but do considering adding the wifi or just use USB to send notification