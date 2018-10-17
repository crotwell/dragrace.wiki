Welcome to the dragrace wiki!

### Pieces Parts:

* [Adafruit MMA8451 Triple-Axis Accelerometer](https://www.adafruit.com/product/2019)
* [XBee Pro series 2 radio](https://www.digikey.com/product-detail/en/digi-international/XBP24CZ7PIT-004/602-1561-ND/5322375). Several variations of antenna that should all be ok, but be careful not to get the slightly more expensive programmable version.
* [SparkFun XBee Explorer Dongle](https://www.sparkfun.com/products/11697) allows access to the XBee via a USB port.
* [Raspberry Pi 3](https://www.adafruit.com/product/3055) We used these with the USB XBee plus biult in WiFi for the inital clock syncing. We thought about just using WiFi for the data transmission but the range was too small for the racetrack.
* USB lithium battery to provide power to the Pis, but any USB compatible power option would work.

### Software

* [Adafruit_CircuitPython_MMA8451](https://github.com/crotwell/Adafruit_CircuitPython_MMA8451) Modified to allow access to the FIFO buffer.

* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/) Don't install more than you need.
* [Java](http://java.com) Java JDK8, not you probably want the JDK, not the JRE.

### Raspbian Install and Extras

Run `sudo raspi-config` and
* change password
* Change locale to EN_US UTF8
* Change timezone to UTC
* Keyboard to Generic 104 PC -> Other -> English US -> English US Macintosh (or whatever keybaord it is)
* WiFi country to US
* Interfacing, enable SSH and I2C

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install python3-pip i2c-tools python3-gpiozero git apache2 ntp
pip3 install digi-xbee adafruit-blinka
git clone https://github.com/crotwell/Adafruit_CircuitPython_MMA8451
cd Adafruit_CircuitPython_MMA8451
python3 setup.py install --user
cd ..
git clone https://github.com/crotwell/dragrace.git
cd dragrace/sensorNode
sudo cp mma8451.service /etc/systemd/system/.
sudo systemctl enable mma8451.service

```
 
Run `i2cdetect -y 1` to verify MMA8451 is hooked up and i2c is enabled, after hooking it up of course.

### XBee

Configure each XBee using [XCTL](https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu) setting
* __PAN ID__:  all should be the same, we used 8FED
* __baud__: we used 115200
* __AP API Enable__: API Enabled with escaping (2)

Also, make one XBee be the controller by enabling controller mode. Note there should only be __ONE__ controller. The controller goes into the laptop. All the other XBees go to sensor nodes, or if needed they can be put in between to make a mesh network to get the data in from distant nodes. 

### Wiring Raspberry Pi and MMA8451

Pi Pin  |  Alt Pi | MMA8451 | Color
--------|---------|---------|---------
1 | 3V power | Power In | Red
3 | GPIO2/SDA1 | SDA | Blue
5 | GPIO3/SCL1 | SCL | Yellow
9 | Ground | Ground | Black
12 | GPIO18 | T1 | Green

So on the Pi the pins should be:

Col1   | Col2
-------|------
Red    |
Blue   |
Yellow |
       |
Black  |
       | Green

And on the MMA8451 

Power | Grd | Vout | T2 | T1 | SCL | SDA | x
------|-----|------|----|----|-----|-----|---
Red   | Black |    |    | Green | Yellow | Blue |



