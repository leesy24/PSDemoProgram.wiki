https://learn.adafruit.com/running-programs-automatically-on-your-tiny-computer/systemd-writing-and-enabling-a-service

PSDemoProgram의 경우 network setup이 완료되고 나서 실행되어야 하므로 "After=connman.service"가 추가되었음


```
~$ cd /lib/systemd/system/
```
```
~$ sudo vi PSDemoProgram.service
```
> [Unit]

> Description=PSDemoProgram Service

> After=connman.service

>  

> [Service]

> ExecStart=/home/debian/PSDemoProgram RELAY_U /dev/ttyO1 10.0.8.86 1024 1025

>  

> [Install]

> WantedBy=multi-user.target

> Alias=PSDemoProgram.service


```
~$ sudo systemctl enable PSDemoProgram.service
```
```
~$ sudo systemctl start PSDemoProgram.service
```
