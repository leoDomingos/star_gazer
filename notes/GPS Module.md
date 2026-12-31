Chosen Module: NEO-6M V2

![](Pasted%20image%2020261231162254.png)

Component Specifications:
* UART Protocol

The module sends standard NMEA 2.3 text sentences (GGA, RMC, GSA, GSV, GLL, VTG, TXT) once every second. This is literally plain text, so reading should be easy enough

For example:
![](Pasted%20image%2020261231170839.png)

Take this line: $GPRMC,,V,,,,,,,,,,N*53

* $ - start of the sentence
* GP - talker ID, means GPS
* RMC - Sentence type
* Now the comma-separated fields (empty means no data yet):
	* *53 - checksum, the XOR of every character between $ and *, written in hex
	* each sentence ends with \r\n of course

Types of sentences:
* RMC - Recommended Minimum (UTC Time, date, status [A = valid / V = invalid], lat/lon, speed, course)
* GGA - Fix Data (UTC Time, lat/lon, fix quality 0/1, satellites used, HDOP, altitude)
* GSA - DOP & Active satellites
* GSV - Satellites in View (how many satellites are visible, then for each one: ID, elevation, azimuth, signal strength)
* GLL - Geographic Position
* VTG - Track & Ground Speed

RMC alone has everything I need. GGA adds altitude, which could be useful if I used this device on top of a mountain for some reason