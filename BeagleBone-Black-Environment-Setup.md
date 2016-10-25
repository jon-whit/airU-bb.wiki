###Dependencies
###System Startup Services
####Clock Initialization
Create a service that will synchronize the system time on system boot up. To start, create a directory and copy the [`clock_init.sh`](https://github.com/jon-whit/airU-bb/blob/develop/system/clock_init.sh) script into that directory:

```
mkdir /usr/share/rtc_ds1307
cp clock_init.sh /usr/share/rtc_ds1307/clock_init.sh
```

####Station Registration
####GPS Daemon
###Mounted Partitions
