#Pi Setup

##Make the image

find drive with `diskutil list`

in this case, it's `/dev/disk2`:

`sudo dd bs=1m if=/Users/scott/Downloads/2015-02-16-raspbian-wheezy.img of=/dev/rdisk2`


also, you've got to unmount the drive with Disk Utility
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

##HDMI Audio

`sudo vim.tiny /boot/config.txt`

```
...
# uncomment if you get no picture on HDMI for a default "safe" mode
hdmi_safe=1
...
# uncomment to force a HDMI mode rather than DVI. This can make audio work in
# DMT (computer monitor) modes
hdmi_drive=2
...
```

##Install Python dependencies

```
sudo apt-get install python-pip
sudo pip install pyfirmata
```

##Clone repository

`git clone https://github.com/pittsburghkids/NightSymphony.git`

##Run Script

```
cd /home/pi/NightSymphony/Python
python nightsymphony.py
```

##Auto Run

`sudo vim.tiny /etc/rc.local`

```
...
# Run Script
cd /home/pi/NightSymphony/Python && python nightsymphony.py &
exit 0
```

##Make Read-only

http://k3a.me/how-to-make-raspberrypi-truly-read-only-reliable-and-trouble-free/

In case that website's gone or changed:
https://github.com/pittsburghkids/NightSymphony/wiki/Make-RasPi-read-only

