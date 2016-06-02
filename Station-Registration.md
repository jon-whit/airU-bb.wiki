### Overview
Station registration is an *automated* process which takes place when an AirU station is powered on. Each time an AirU station is powered on, the station runs a registration script (`register-station.py`) which registers the station ID with the [AirU web service][1]. If the station has already been powered on for the first time and has successfully registered with the AirU web service, then subsequent power cycles will **not** affect the registration status of the device.

#### Dependencies
* AirU station on WiFi or Ethernet
* An account on the [AirU website][2]
* Station ID # (found on the bottom of the station)

### End User's Responsibility

### Registration Process

[1]: http://air.eng.utah.edu/
[2]: http://air.eng.utah.edu/#/modal/login/