**kweb3 requires OctoPrint 1.2.9**  
**Currently this only works on the develop branch of TouchUI (0.3.2)**

- [Fresh install](#fresh-install) 
- [Upgrade from Iceweasel](#upgrade-from-iceweasel)

#### Edit `/etc/defaults/touchui` after all the steps and change `start_iceweasel.xinit` into `start_kweb.xinit`


## Fresh install
1. [Make sure you boot to the command line](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
1. Make sure you're up-to-date with packages:

   ````
   sudo apt-get update
   sudo apt-get upgrade
   ````
1. [Install the Minimal Kiosk Browser](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=40860)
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

1. Reboot
  - You can also safely remove ``autostart.zip``. Do __not__ remove the directory ``~/OctoPrint-TouchUI-autostart`` and if you change the path of this directory then edit the file ``/etc/default/touchui`` with the new path.
    
  - Troubleshooting:
    - [Boots to Blackscreen](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#boots-to-blackscreen)
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)

## Upgrade from Iceweasel
1. [Install the Minimal Kiosk Browser](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=40860)
1. Remove the old autostart files:

   ````
   rm -rf ~/OctoPrint-TouchUI-autostart/
   ````
1. Continue on to [Fresh install](#fresh-install) and skip to step 6.