## 1. GSC2 - Getting 2D Scans with average for scans and points of data
 - This is expansion version of GSCN data format of sensor.
 - This func code support only on RELAY mode.
 - Added average number for averaging scan data.
 - Added average number for averaging point data.

Request from the control program:
```
< GSC2 > < Length > <Scan average number> <Point average number> < CRC >
```
where
```
 “GSC2”: the function code.
 Length: size of the data record, without “GSC2” and size of the CRC checksum.
 Scan average number: the number of the requested average for scan data
 Point average number: the number of the requested average for point data
 CRC: Checksum
```