## 1. GSC2 - Getting 2D Scans with average point data
 - This support only RELAY function.
 - This is extension version of GSCN data format of sensor.
 - Added average number for averaging point data.

Request from the control program:
```
< GSC2 > < length > <scan number> <average number> < CRC >
```
where
```
 “GSC2”: the function code.
 Length: size of the data record, without “GSC2” and size of the CRC checksum.
 Scan number: the number of the requested scan
 Average number: the number of the requested average for point data
 CRC: Checksum
```