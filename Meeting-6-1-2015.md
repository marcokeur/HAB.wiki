Er is gekeken naar de MQTT framework maar een interface is nog niet gedefinieerd.
Dus dat is deze meeting gedaan

Camera-team:
- kijken of een script voor herkenning van goede/slechte foto's gebruikt kan worden binnen het camerateam.
(link heeft Marco)
- kijken naar manieren van versturen van en jpeg: http://www.timzaman.com/?p=1872
432x240 is het formaat foto wat momenteel van de gopro webstream komt. Dit is het formaat wat verstuurd gaat worden.

Voor de broker is er gekozen ZeroMQ. Voor deze broker zijn 'topics' nodig. Voor het bepalen van de 'topics' is er bepaald dat we kijken naar de verschillende berichten die verstuurd gaat worden.
- (string)         new picture --> path
- (string)         Gps
- (f2.1)(celcius)  temperature inside
- (f2.1)(celcius)  temperature outside
- (int)(mbar)      air pressure
- (f2.1)(%)        humidity
- (int)(meters)    altitude

### Gekozen topics:
- /camera/picture/location
- /sensor/gps/location
- /sensor/temperature/inside
- /sensor/temperature/outside
- /sensor/airpressure
- /sensor/humidity
- /sensor/gps/altitude
- /communication/rf
- /communication/gsm

### Actiepunt:
- bekijken op de kaart waar de ballon heen zou vliegen. ook voor PR mogelijkheden voor de site.
- beaglebone online hangen zodat deze voor de verschillende teams beschikbaar is. Ook het opzetten van de zeroMQ.
- Tom B: email maken voor informatie over helium: http://www.ballonnen.nl/helium-apparatuur.htm