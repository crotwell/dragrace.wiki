Welcome to the dragrace wiki!

### Pieces Parts:

* [Adafruit MMA8451 Triple-Axis Accelerometer](https://www.adafruit.com/product/2019)
* [XBee Pro series 2 radio](https://www.digikey.com/product-detail/en/digi-international/XBP24CZ7PIT-004/602-1561-ND/5322375). Several variations of antenna that should all be ok, but be careful not to get the slightly more expensive programmable version.
* [SparkFun XBee Explorer Dongle](https://www.sparkfun.com/products/11697) allows access to the XBee via a USB port.
* [Raspberry Pi 3](https://www.adafruit.com/product/3055) We used these with the USB XBee plus biult in WiFi for the inital clock syncing. We thought about just using WiFi for the data transmission but the range was too small for the racetrack.
* USB lithium battery to provide power to the Pis, but any USB compatible power option would work.

### Software on Pi

* [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/) Don't install more than you need.
* [Adafruit Blinka](https://github.com/adafruit/Adafruit_Blinka) allows CircuitPython stuff to run on Pi
* [Adafruit_CircuitPython_MMA8451](https://github.com/crotwell/Adafruit_CircuitPython_MMA8451) Modified to allow access to the FIFO buffer, only on the Pis.
* [Dragrace](https://github.com/crotwell/dragrace) the sensorNode subdirectory

### Software on Laptop
* [XCTL](https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu) XBee config utility from Digi
* [Java](http://java.com) Java JDK8, not you probably want the JDK, not the JRE, only on the laptop.
* [Dragrace](https://github.com/crotwell/dragrace) the centralArchive and wwwStatus subdirectories
* git, although you can download from github by hand if needed.

### Raspbian Install and Extras

Install Raspbian Stretch Lite per the RaspberryPi.org [instructions](https://www.raspberrypi.org/documentation/installation/installing-images/README.md). Log in to the Pi and run `sudo raspi-config` and
* change password
* Change locale to EN_US UTF8
* Change timezone to UTC
* Keyboard to Generic 104 PC -> Other -> English US -> English US Macintosh (or whatever keybaord it is)
* WiFi country to US
* Interfacing, enable SSH and I2C

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install python3-netifaces python3-pip i2c-tools python3-gpiozero git apache2 ntp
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

We set up the Pi's WiFi to connect to a MyFi cell internet access thingy, and booted each Pi near the MyFi and waited (10 minutes, or more...) to try to give NTP a chance to sync the Pi's clock before deploying them around the track. More or less works, but of course if there is a power cycle, you lose time, and if the batteries need to be swapped, the process starts all over again. Would be very nice to tunnel NTP or some timekeeping info across the XBees, one day.

Run `i2cdetect -y 1` to verify MMA8451 is hooked up and i2c is enabled, after hooking it up of course.

The `systemctl enable` command causes the python script to execute on boot. You can manually stop it with `sudo systemctl stop mma8451.service` and then start it with `sudo systemctl start mma8451.service`. Also, it can be run directly from the dragrace/sensorNode directory with `python3 MMA8451.py` and a `q` will exit.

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
 skip  |
Black  |
 skip  | Green

And on the MMA8451 

Power | Grd | Vout | T2 | T1 | SCL | SDA | x
------|-----|------|----|----|-----|-----|---
Red   | Black |    |    | Green | Yellow | Blue |

### Laptop setup

Probably best to create a new directory called `RUN` or something parallel inside dragrace.
```
cd dragrace
mkdir RUN
git clone https://github.com/iris-edu/ringserver.git
cd ringserver
make
cp ringserver ../RUN/.
cd ..
cd centralArchive
gradle explodeBin
cp -r build/explode/* ../RUN/.
cp ringserver.conf ../RUN
cd ../RUN
mkdir Data
mkdir ring
cp -r ../wwwStatus/* Data/.
```
Then you likely want to have one shell window to run ringserver with `cd dragrace/RUN ; ./ringserver ringserver.conf`

In a second Terminal window `cd dragrace/RUN ; bin/horseyTime`

Within the horseyTime window while it is running you can do things like:
```
 help
Known commands are: q nd stop start status gain sps queue help
status
Sent to 0x02,0xdf
Send Command: status to 1 xbees.
Info: XB01 stopped
gain
Sent to 0x02,0xdf
Send Command: gain to 1 xbees.
Info: XB01 gain=2
sps
Sent to 0x02,0xdf
Send Command: sps to 1 xbees.
Info: XB01 sps=50
queue
Sent to 0x02,0xdf
Send Command: queue to 1 xbees.
Info: XB01 queue=0
start
Sent to 0x02,0xdf
Send Command: start to 1 xbees.
Info: XB01 started
status
Sent to 0x02,0xdf
Send Command: status to 1 xbees.
Info: XB01 started
```

where the commands are:

Command | Desc
--------|------
help    | print help message
nd      | broadcast node discover packet to remote xbees, which will them cause a line to print as they respond
status  | each Pi responds with its current stop/start status
gain    | each Pi responds with its gain, ie max range, 2g, 4g or 8g
sps     | each Pi responds with its current sample rate, 200, 100, 50, 12.5, ...
start   | start sending data from any Pi that is not already sending
stop    | stop sending data. Note data is saved locally on the Pi in raw format even after a stop
queue   | size of the send queue on each Pi, hopefully zero
q       | quit horseyTime

We found it helpful to have the controller XBee powered on first, and to keep it powered on, so using a USB hub may be helpful on the laptop as the XBee dongle is wide and interferes with the power and/or monitor plug.

The Pis boot up into `stop` mode, and so will record locally but not send data to the central laptop until they receive a `start` command from horseyTime.

### Status

The ringserver, via the .conf file, displays web pages at [http://localhost:8081](http://localhost:8081) and the pages are:
* [http://localhost:8081/dragrace.html](http://localhost:8081/dragrace.html) - displays 1 hour of data, currently you have to edit the js to change the hour/station. Yes this is bad.
* [http://localhost:8081/realtime.html](http://localhost:8081/realtime.html) - display realtime data as it flows for one station, has a chooser but the list of stations is only in the js.
* [http://localhost:8081/allrealtime.html](http://localhost:8081/allrealtime.html) - displays realtime for one channel from all stations, list is also in the js.

Future work, but would these web pages really need cleaning up and better configuration/automation.

***

# Buyer Beware

All these instructions are based on scraps of paper and my memory after the fact. Hopefully they are mostly correct, but there is a good chance of mistakes, omissions and downright lies, so be careful.

Enjoy...

🏇 🐝 
