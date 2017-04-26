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



sudo systemctl disable graphical.target

sudo systemctl disable systemd-random-seed.service

sudo systemctl disable sound.target


```
  510  sudo apt-get autoremove lightdm
  511  sudo apt-get autoremove apache2
  512  sudo apt-get autoremove hdparm 
  513  sudo apt-get autoremove hostapd
  515  sudo apt-get autoremove haveged
  517  sudo apt-get autoremove ppp 
  518  sudo apt-get autoremove alsa-utils 
  519  sudo apt-get autoremove wpasupplicant 
  520  sudo apt-get autoremove bb-wl18xx-firmware 
  521  sudo apt-get autoremove bonescript 
  522  sudo apt-get autoremove bone101 
  535  sudo apt-get autoremove c9-core-installer 
  541  sudo apt-get autoremove bb-node-red-installer 
  549  sudo apt-get autoremove libasound2
  551  sudo apt-get autoremove libasound2-data 
  553  sudo apt-get autoremove libgraphite2-3 
  565  sudo apt-get autoremove keyboard-configuration 
  577  sudo apt-get autoremove ti-wlconf 
  586  sudo apt-get autoremove cpufrequtils 
  587  sudo apt-get autoremove libcpufreq0 
  591  sudo apt-get autoremove apache2-utils
  593  sudo apt-get autoremove libegl1-mesa
  595  sudo apt-get autoremove libglu1-mesa
  597  sudo apt-get autoremove libglapi-mesa

```
