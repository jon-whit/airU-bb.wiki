###Dependencies
#### Latest Source
Download the latest software stack for the devices by cloning this repository:

```
mkdir /root/GitHub
cd /root/GitHub
git clone https://github.com/jon-whit/airU-bb.git
```
#### APT Packages
The following Apt packages are necessary for the system to operate properly:

* `build-essential`
* `python-dev`
* `python-smbus`
* `anacron`
* `gpsd`
* `gpsd-clients`

To install these, issue the command:

```
sudo apt-get update
sudo apt-get install build-essential python-dev python-smbus anacron gpsd gpsd-clients
```

#### Python Packages (through PIP)
A few non-default Python packages need to be installed:
* `Adafruit_BBIO`
* `Adafruit_GPIO`
* `Adafruit_BMP`
* `Adafruit_DHT`
* `pyserial`

You can install these easily using the [`requirements.txt`](https://github.com/jon-whit/airU-bb/blob/develop/requirements.txt) file provided:

```
pip install -r requirements.txt
```

---

###System Startup Services
####Clock Initialization
We're going to create a service that will synchronize the system time on system boot up. 

To start, create a directory and copy the [`clock_init.sh`](https://github.com/jon-whit/airU-bb/blob/develop/system/clock_init.sh) script into that directory:

```
mkdir /usr/share/rtc_ds1307
cp /root/GitHub/airU-bb/system/clock_init.sh /usr/share/rtc_ds1307/
```

Next, we'll create a service that will get started on boot, and execute the script we just created. To do this, copy the [`rtc-ds1307.service`](https://github.com/jon-whit/airU-bb/blob/develop/system/rtc-ds1307.service) into the *systemd* system services directory:

```
cp rtc-ds1307.service /lib/systemd/system/rtc-ds1307.service
```

Finally, we need to actually enable the service so it starts each time as the system boots:

```
systemctl enable rtc-ds1307.service
```
####Station Registration
We're going to create a service that will register the system on boot up.

To start, create a directory and copy the [`register-station.sh`](https://github.com/jon-whit/airU-bb/blob/develop/system/register-station.sh) script into that directory:

```
cp register-station.sh /usr/local/bin/register-station.sh
```

Next, we'll create a service that will get started on boot, and execute the script we just created. To do this, copy the [`register-station.service`](https://github.com/jon-whit/airU-bb/blob/develop/system/register-station.service) into the *systemd* system services directory:

```
cp register-station.service /lib/systemd/system/register-station.service
```

Finally, we need to actually enable the service so it starts each time as the system boots:

```
systemctl enable register-station.service
```

####GPS Daemon
The Debian load on the BeagleBone Black doesn’t use the `/etc/init.d/gpsd` file out of the box to start and stop the GPS daemon. It uses the default `/lib/systemd/system/gpsd.service` file to start and stop the daemon.

The problem with this is the gpsd.service file does not use the information in the `/etc/default/gpsd` file, which contains the configuration information for the GPS daemon.

To fix this, simply replace the gpsd.service file with the [`gpsd.service`](https://github.com/jon-whit/airU-bb/blob/develop/system/gpsd.service) file provided in this repository:

```
cp gpsd.service /lib/systemd/system/gpsd.service
```

Finally, set the GPSd options using the *`dpkg-reconfigure`* command by following the **"Setting the gpsd options"** guide section [linked here](http://tinkernow.com/2015/02/beaglebone-black-gpsd-setup-debian/). In (Step 3), set the device to `/dev/ttyO2` instead of `/dev/ttyO4`.

---

#### Toolchain Cron & Anacron Job Setup
##### Cron Job(s)
To add the system Cron Jobs for the toolchain, enter the `crontab -e` command at the stations terminal interface and add the following entries (omitting the descriptions):

```*/1 * * * * python /root/GitHub/airU-bb/data-gather.py``` - Samples the sensor (occurs every minute).

```*/90 * * * * python /root/GitHub/airU-bb/data-upload.py``` - Uploads any data collected in *Field mode* which has not been uploaded yet (occurs every 90 minutes).

##### Anacron Job(s)
To add the system Anacron Job(s) for the toolchain, append the entries below (omitting the descriptions) to the `/etc/anacrontab` file:

```365	10	cron.clean	--report	python /root/GitHub/airU-bb/data-clean.py``` - Cleans any residual data (occurs every year).