# Some calculations
Lets say our payload is 250 grams. We take a 600grams balloon. This balloon bursts (according to specs) at around 28KM's height. The climb rate of this balloon is 325 meter/minute. So this means that we have a predicted flight time of (28000/325) ~ 86 minutes.

This information can be used to calculate a trajectory of the balloon (useful to kinda know where it lands). See [http://predict.habhub.org/](http://predict.habhub.org/) for a calculator.

# Resources
[Balloon and Parachute (ebay)](http://www.ebay.nl/itm/High-Altitude-Weather-Balloons-Parachutes-200g-600g-1200g-/261224601780?pt=UK_Health_Beauty_Make_Up_Cosmetics_Foundation_PP&var=&hash=item3cd23318b4)

# Balloon software architecture
We decided to separate our logic in modules to prevent one module taking down all functionality. This will make the whole balloon more robust.

To realize this we decided to use [zeromq](zeromq.org). We created a broker application which can be found in our repository under balloon/zeromq/src/main/python/message_broker.py. There are also several examples in python that show how to setup publishers and subscribers or combined applications (balloon/zeromq/src/test/python/).

![Architecture with zeromq](http://i.stack.imgur.com/QsuVN.png)

When just subscribing to topics, see subscriber.py. When just publishing data independently, see publisher.py. When doing both (e.g. imageprocessing will subscribe to the camera to acquire the location of images and will publish messages that indicate which images are suitable for sending to the ground), see pubsubber.py

Currently our broker listens to publishers at port 5560 and to subscribers at port 5559. This means that a sensor that produces data only will follow the publisher example and connect to port 5560. The module that will listen for these sensor values and send them to the ground will connect to port 5559.

Messages are published on a given topic, allowing each module to subscribe to the exact topics it is interested in. This is demonstrated as well in the examples. The publisher example publishes on the topics A, B and C. The subscriber example listens to A and C. The pubsubber example produces on D and listens to B and D.

## Topics

The topics that are used in the balloon are described here. The topic is a string and a description of the payload is given for each topic.

### /camera/picture/raw/location
Indicates the path to a raw image from the camera.

### /camera/picture/processed/location
Indicates the path to an image from the camera, that has been through analysis and is ready for sending.

### /sensor/gps/location
(string) Gps position (format?)
### /sensor/temperature/inside
(f2.1)(celcius) temperature inside the payload of the balloon.
### /sensor/temperature/outside
(f2.1)(celcius) temperature outside of the balloon
### /sensor/airpressure
(int)(mbar) air pressure
### /sensor/humidity
(f2.1)(%) humidity
### /sensor/gps/altitude
(int)(meters) altitude
### /communication/rf
### /communication/gsm
