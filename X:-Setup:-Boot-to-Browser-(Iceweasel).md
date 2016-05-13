# DEPRECATED

_This will boot your Pi instantly to a browser without any other nonsense_

1. [Make sure you boot to command line](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
1. Make sure you're up-to-date with packages:

   ````
   sudo apt-mark hold raspberrypi-bootloader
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
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.init /etc/init.d/touchui
   sudo chmod +x /etc/init.d/touchui
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.default /etc/default/touchui
   sudo update-rc.d touchui defaults
   ````

1. Run ``sudo dpkg-reconfigure x11-common`` and allow Anybody to run xinit.

1. Run ``sudo nano /etc/defaults/touchui``  and change `start_chromium.xinit` into `start_iceweasel.xinit`

1. Reboot (& does it work?)
  - You can also safely remove ``autostart.zip``. Do __not__ remove the directory ``~/OctoPrint-TouchUI-autostart`` and if you change the path of this directory then edit the file ``/etc/default/touchui`` with the new path.
  - Troubleshooting:
    - [Boots to Blackscreen](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#boots-to-blackscreen)
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)

1. _Optional:_  
   [Fine tweak your Iceweasel](#tweaks).

### Command line
  - Stop TouchUI:  
    `sudo service touchui stop`
  - Start TouchUI:  
    `sudo service touchui start`
  - Restart TouchUI:  
    `sudo service touchui restart`


# Tweaks:
### Hide the 'statusbar' (a.k.a. the bottom bar) which shows the URL.
1. Goto ``/home/pi/.mozilla/firefox/<your default folder>/chrome/``  
   _if you have already a custom userChrome.css then skip step 2 but normally you don't have it_
1. Run ``cp userChrome-example.css userChrome.css``
1. Run ``nano userChrome.css``
1. Add the following on the bottom of this document (important: leave the rest of this document intact)

   ````
   statuspanel[type="overLink"] {
         display: none !important;
   }
   ````
1. Save (CTR-O, Enter, CTR-X)
1. Reboot TouchUI (``sudo service touchui restart`` or reboot your Pi)