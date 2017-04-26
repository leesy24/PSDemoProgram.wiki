```
sudo systemctl disable apache2.service
sudo systemctl disable hdparm.service
sudo systemctl disable lightdm.service
sudo systemctl disable hostapd.service
sudo systemctl disable bb-wl18xx-bluetooth.service
sudo systemctl disable bb-wl18xx-wlan0.service
sudo systemctl disable cloud9.socket
sudo systemctl disable bonescript.socket
sudo systemctl disable node-red.socket
sudo systemctl disable bonescript-autorun.service
sudo systemctl disable systemd-timesyncd.service
sudo systemctl disable haveged.service
sudo systemctl disable pppd-dns.service
sudo systemctl mask alsa-restore.service
sudo systemctl mask wpa_supplicant.service
```



sudo systemctl disable wpa_supplicant.service
sudo systemctl disable graphical.target
sudo systemctl disable systemd-random-seed.service
sudo systemctl disable sound.target
sudo systemctl disable alsa-restore.service
sudo systemctl disable alsa-utils.service
