# DEPRECATED
# This is a guide for Debian Wheezy

**kweb3 requires OctoPrint 1.2.9 and TouchUI 0.3.2, for older versions install [Iceweasel](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Boot-to-Browser-(Iceweasel))**

- [Fresh install](#fresh-install) 
- [Upgrade from Iceweasel](#upgrade-from-iceweasel)

## Fresh install
1. [Make sure you boot to the command line](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
1. Make sure you're up-to-date with packages:

   ````
   sudo apt-mark hold raspberrypi-bootloader
   sudo apt-get update
   sudo apt-get upgrade
   ````

1. Install the Minimal Kiosk Browser
   ````
   wget -P /home/pi/ http://steinerdatenbank.de/software/kweb-1.6.8.tar.gz
   tar -xzf /home/pi/kweb-1.6.8.tar.gz
   cd /home/pi/kweb-1.6.8
   ./debinstall
   ````
1. Install X.org and stuff:

   ````
   sudo apt-get install matchbox xinit x11-xserver-utils unclutter
   ````

1. Run ``sudo dpkg-reconfigure x11-common`` and allow Anybody to run xinit.

1. Get the TouchUI boot files:
   ````
   wget -P /home/pi/ https://github.com/BillyBlaze/OctoPrint-TouchUI/archive/autostart.zip
   unzip -d /home/pi/ /home/pi/autostart.zip
   ````

1. Copy service file and register it as auto boot:
   ````
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.init /etc/init.d/touchui
   sudo chmod +x /etc/init.d/touchui
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.default /etc/default/touchui
   sudo update-rc.d touchui defaults
   ````

1. Run ``sudo nano /etc/defaults/touchui``  and change `start_chromium.xinit` into `start_iceweasel.xinit`

1. Reboot
  - You can also safely remove ``autostart.zip``. Do __not__ remove the directory ``~/OctoPrint-TouchUI-autostart`` and if you change the path of this directory then edit the file ``/etc/default/touchui`` with the new path.
  - If you would like to stream your webcam to a touchscreen, then we recommend installing the SnapStream plugin from OctoPrints repository. (Lower CPU usage)
    
  - Troubleshooting:
    - [Boots to Blackscreen](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#boots-to-blackscreen)
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)
    - [Webcam image not working](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#webcam-image-not-working)

## Upgrade from Iceweasel
1. [Install the Minimal Kiosk Browser](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=40860)
1. Remove the old autostart files:

   ````
   rm -rf ~/OctoPrint-TouchUI-autostart/
   ````
1. Continue on to [Fresh install](#fresh-install) and skip to step 6.