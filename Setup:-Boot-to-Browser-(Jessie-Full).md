# UPDATE IN PROGRESS DO NOT FOLLOW THIS GUIDE UNTILL 0.3.4 IS RELEASED


#### This is a guide for Debian Jessie
Follow [this guide](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Boot-to-Browser-(OctoPi-or-Jessie-Light)) for OctoPi or Jessie Light.

-------

- [Fresh install](#fresh-install) 
- [Upgrade from Iceweasel](#upgrade-from-iceweasel)

## Fresh install
1. [Make sure you boot to the command line](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
1. Make sure you're up-to-date with packages:

   ````
   sudo apt-get update
   ````
1. [Install Chromium](https://www.raspberrypi.org/forums/viewtopic.php?t=121195)
1. Install X.org and stuff:

   ````
   sudo apt-get install matchbox xinit x11-xserver-utils unclutter
   ````

1. Allow X11 to run as anybody by running the following command:

   ````
   sudo sed -i 's/allowed_users=console/allowed_users=anybody/' /etc/X11/Xwrapper.config
   ````

1. Get the TouchUI boot files:
   ````
   wget -P /home/pi/ https://github.com/BillyBlaze/OctoPrint-TouchUI/archive/autostart.zip
   unzip -d /home/pi/ /home/pi/autostart.zip		
   ````
 		 
1. Copy service file and register it as auto boot:		 1. Copy service file and register it as auto boot:
   ````
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.init /etc/init.d/touchui
   sudo chmod +x /etc/init.d/touchui
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.default /etc/default/touchui
   sudo update-rc.d touchui defaults
   ````

1. Reboot
  - Do __not__ remove the directory ``~/TouchUI-autostart`` and if you change the path of this directory then edit the file ``/etc/default/touchui`` with the new path.
  - Don't forget to turn on __Touchscreen mode__ in the TouchUI Setting dialog to enhance performance.
    
  - Troubleshooting:
    - [Boots to Blackscreen](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#boots-to-blackscreen)
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)
    - [Webcam image not working](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#webcam-image-not-working)

## Upgrade from Iceweasel / KWEB
1. [Install Chromium](https://www.raspberrypi.org/forums/viewtopic.php?t=121195)
1. Remove the old autostart files:

   ````
   rm -rf ~/OctoPrint-TouchUI-autostart/
   ````
1. Continue on to [Fresh install](#fresh-install) and skip to step 6.