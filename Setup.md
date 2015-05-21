#Pi Setup

##Make the image

`sudo dd bs=1m if=/Users/scott/Downloads/2015-02-16-raspbian-wheezy.img of=/dev/rdisk2`

##Apply Updates

```
sudo apt-get update
sudo apt-get upgrade
```

##Update Firmware

```
sudo apt-get install rpi-update
sudo rpi-update
```

##USB audio 

`sudo vim.tiny /etc/modprobe.d/alsa-base.conf`

```
...
options snd-usb-audio index=0
...
```

##Install Python dependencies

```
sudo apt-get install python-pip
sudo pip install pyfirmata
```

##Remove Unneeded Software

```
sudo apt-get remove --purge wolfram-engine triggerhappy cron anacron logrotate dbus dphys-swapfile xserver-common lightdm fake-hwclock pulseaudio
sudo insserv -r x11-common
sudo insserv -r alsa-utils
sudo apt-get autoremove --purge

```

##Replace Logger
```
sudo apt-get install busybox-syslogd
dpkg --purge rsyslog
```

##Replace paths

```
sudo rm -rf /var/lib/dhcp/ /var/run /var/spool /var/lock
sudo ln -s /tmp /var/lib/dhcp
sudo ln -s /tmp /var/run 
sudo ln -s /tmp /var/spool
sudo ln -s /tmp /var/lock
```

##Disable swap and filesystem checks and make readonly
`sudo vim.tiny /boot/cmdline.txt`

`dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait fastboot noswap ro`

##Edit fstab

`sudo vim.tiny /etc/fstab`

```
proc              /proc           proc    defaults     0       0
/dev/mmcblk0p1    /boot           vfat    defaults,ro  0       2
/dev/mmcblk0p2    /               ext4    defaults,ro  0       1
tmpfs             /tmp            tmpfs   defaults     0       0
```

##Enable/Disable Read/Write
`sudo mount -o remount,rw /`
`sudo mount -o remount,ro /`

##Clone repository

`git clone https://github.com/pittsburghkids/NightSymphony.git`

##Install Modules

```
cd /home/pi/NightSymphony/Node
npm install
```

##Run Script

`node nightsymphony.js`