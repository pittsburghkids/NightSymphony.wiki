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

##Update Firmware - dont do this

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
##Auto Mount Thumb Drive for Logging - don't do this
`/etc/fstab` should read
```
proc            /proc           proc    defaults               0       0
/dev/mmcblk0p1  /boot           vfat    defaults,ro            0       2
/dev/mmcblk0p2  /               ext4    defaults,ro            0       1
/dev/sda1       /mnt/logs       vfat    defaults,uid=pi,gid=pi 0       2
# a swapfile is not a swap partition, so no using swapon|off from here on, use  dphys-swapfile swap[on|off]  for that
```

##Auto Run

`sudo vim.tiny /etc/rc.local`

```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ];
then
  printf "My IP address is %s\n" "$_IP"
else
  printf "No network connection.\n"
fi

# Check if thumb drive got mounted
# mounting should have been done by etc/fstab
#if grep -qs '/mnt/logs' /proc/mounts;
#then
#  # Run symphony script with logging
#  filename=$(ls /mnt/logs -l | wc -l)
#  echo "Thumb drive found. logging to $filename-log.txt"
#  cd /home/pi/NightSymphony/Python
#  # run script in infinite loop
#  # so script can exit to reset USB
#  while true
#  do
#    python -u nightsymphony.py /mnt/logs/$filename-log.txt 2> /mnt/logs/$filename-err.txt
#  done

#else
#  echo "Thumb drive not found. No logs will be saved."
  # Run symphony script without logging
  cd /home/pi/NightSymphony/Python
  while true
  do
    python nightsymphony.py
  done
#fi

exit 0

```

##Make Read-only

http://k3a.me/how-to-make-raspberrypi-truly-read-only-reliable-and-trouble-free/

In case that website's gone or changed:
https://github.com/pittsburghkids/NightSymphony/wiki/Make-RasPi-read-only


##Mac dependencies
To get script to work on mac, in addition applicable things above, you need to install macports ( https://www.macports.org/install.php ) so that you can install usbutils (`sudo port install usbutils`) so that you and the python script can use `lsusb`
