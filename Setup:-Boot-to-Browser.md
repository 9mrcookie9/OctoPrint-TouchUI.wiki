_This will boot your Pi instantly to a browser without any other nonsense_

1. [Make sure you boot to command line](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
1. Make sure you're up-to-date with packages:

   ````
   sudo apt-get update
   sudo apt-get upgrade
   ````
1. Install X.org, iceweasel and stuff:

   ````
   sudo apt-get install matchbox xinit x11-xserver-utils unclutter iceweasel
   ````

1. Get the TouchUI boot files:
   ````
   wget -P /home/pi/ https://github.com/BillyBlaze/OctoPrint-TouchUI/archive/autostart.zip
   unzip -d /home/pi/ /home/pi/autostart.zip
   ````

1. Copy service file and register it as auto boot:
   ````
   sudo cp /home/pi/OctoPrint-TouchUI-autostart/touchui.init /etc/init.d/touchui
   sudo chmod +x /etc/init.d/touchui
   sudo update-rc.d touchui defaults
   ````

1. Reboot
  - You can also safely remove ``autostart.zip``. Do __not__ remove the directory ``~/OctoPrint-TouchUI-autostart`` and if you change the path of this directory then update ``/home/pi/OctoPrint-TouchUI-autostart/touchui.init`` with the new path and redo step 5.

1. _Optional:_  
   [Fine tweak your Iceweasel](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Tweaks:-Iceweasel).

### Command line
  - Stop TouchUI:  
    `sudo service touchui stop`
  - Start TouchUI:  
    `sudo service touchui start`
  - Restart TouchUI:  
    `sudo service touchui restart`


### Troubleshooting:
- __I get the error `User pi is not authorized to run xinit`__  
  Run ``sudo dpkg-reconfigure x11-common`` and allow Anybody to run xinit
