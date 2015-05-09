#Pi Setup

##Make the image

`#sudo dd bs=1m if=/Users/scott/Downloads/2015-02-16-raspbian-wheezy.img of=/dev/rdisk2`

##Boot and Connect

Run setup to expand filesystem and change sound to HDMI.

`#sudo raspi-config`

##DNS

`#sudo vim.tiny /etc/resolv.conf`

```
nameserver 192.168.2.1
nameserver 8.8.8.8
nameserver 8.8.4.4
```

##Network

`#sudo vim.tiny /etc/network/interfaces`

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

`#sudo vim.tiny /etc/ssh/sshd_config`

```
...
UseDNS no
```

##Apply Updates

```
#sudo apt-get update
#sudo apt-get upgrade
```

##Clone repository

`git clone https://github.com/pittsburghkids/NightSymphony.git`

##Install NPM and Update

```
wget http://node-arm.herokuapp.com/node_latest_armhf.deb 
sudo dpkg -i node_latest_armhf.deb
```

##Install Modules

```
cd /home/pi/NightSymphony/Node
npm install
```

##Configure HDMI Audio

`sudo vim.tiny /boot/config.txt`

```
...
# uncomment to force a HDMI mode rather than DVI. This can make audio work in
# DMT (computer monitor) modes
hdmi_drive=2
...
```

##Install Mplayer

`#sudo apt-get install mplayer`

##Run Script

`node nightsymphony.js`

##Make Raspbian Read Only

https://github.com/tvdzwan/hyperion/wiki/Make-Raspbian-Read-Only