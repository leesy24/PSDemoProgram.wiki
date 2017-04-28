https://learn.adafruit.com/running-programs-automatically-on-your-tiny-computer/systemd-writing-and-enabling-a-service

```
~$ cd /lib/systemd/system/
```
```
~$ sudo vi PSDemoProgram.service
```
> [Unit]
> Description=PSDemoProgram Service
>  
> [Service]
> ExecStart=/home/debian/PSDemoProgram RELAY_U /dev/ttyO1 10.0.8.86 1024 1025
> StandardOutput=null
>  
> [Install]
> WantedBy=multi-user.target
> Alias=PSDemoPrograM.service

```
~$ sudo systemctl enable PSDemoProgram.service
```
```
~$ sudo systemctl start PSDemoProgram.service
```