###Dependencies
###System Startup Services
####Clock Initialization
We're going to create a service that will synchronize the system time on system boot up. 

To start, create a directory and copy the [`clock_init.sh`](https://github.com/jon-whit/airU-bb/blob/develop/system/clock_init.sh) script into that directory:

```
mkdir /usr/share/rtc_ds1307
cp clock_init.sh /usr/share/rtc_ds1307/clock_init.sh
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
####GPS Daemon
###Mounted Partitions
