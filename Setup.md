#Pi Setup

##Make the image

`sudo dd bs=1m if=/Users/scott/Downloads/2015-02-16-raspbian-wheezy.img of=/dev/rdisk2`

##Update Firmware

```
sudo apt-get install rpi-update
sudo rpi-update
```

##Apply Updates

```
sudo apt-get update
sudo apt-get upgrade
```

##Run setup

`sudo raspi-config`

##DNS

`sudo vim.tiny /etc/resolv.conf`

```
nameserver 192.168.2.1
nameserver 8.8.8.8
nameserver 8.8.4.4
```

##Network

`sudo vim.tiny /etc/network/interfaces`

```
auto lo

iface lo inet loopback

auto eth0
iface eth0 inet static
address 192.168.2.2
netmask 255.255.255.0
gateway 192.168.2.1

#allow-hotplug wlan0
#iface wlan0 inet manual
#wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet dhcp
```

##SSH Fix

`sudo vim.tiny /etc/ssh/sshd_config`

```
...
UseDNS no
```

##Install NPM and Update

```
wget http://node-arm.herokuapp.com/node_latest_armhf.deb 
sudo dpkg -i node_latest_armhf.deb
```

##Install Mplayer

`sudo apt-get install mplayer`

##Configure HDMI Audio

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

##USB audio 
##Install libasound2-dev

##Remove Unneeded Software

```
sudo apt-get remove --purge wolfram-engine triggerhappy cron anacron logrotate dbus dphys-swapfile xserver-common lightdm fake-hwclock
sudo insserv -r x11-common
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
