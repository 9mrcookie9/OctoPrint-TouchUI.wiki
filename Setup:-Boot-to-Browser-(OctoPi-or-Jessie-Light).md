#### This is a guide for Jessie Light or OctoPi (0.13 and higher)
Follow [this guide](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Boot-to-Browser-(Jessie-Full)) for Jessie Full.

-------

1. Make sure all packages are up-to-date:
    ````
    sudo apt-get update
    ````

1. [Install Chromium](https://www.raspberrypi.org/forums/viewtopic.php?t=121195)

1. Install all required modules:
    ````
    sudo apt-get install --no-install-recommends xinit xserver-xorg xserver-xorg-video-fbdev matchbox x11-xserver-utils unclutter
    ````

1. Register your touchscreen to X11:
    ````
    sudo nano /usr/share/X11/xorg.conf.d/99-fbdev.conf
    ````

    __and paste this__

    ````
    Section "Device"
      Identifier "touchscreen"
      Driver "fbdev"
      Option "fbdev" "/dev/fb1"
    EndSection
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
  - Don't forget to turn on __Touchscreen mode__ in the TouchUI Setting dialog to enhance performance.
    
  - Troubleshooting:
    - [Boots to Blackscreen](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#boots-to-blackscreen)
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)
    - [Webcam image not working](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#webcam-image-not-working)