#### This is a guide for Jessie Light or OctoPi (0.13 and higher)
Follow [this guide](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Boot-to-Browser-(Jessie-Full)) for Jessie Full.

-------
1. Make sure you've [expanded your file system](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)

1. Make sure you've your touchscreen working by installing the required drivers.

1. Make sure all packages are up-to-date:
    ````
    sudo apt-get update
    ````

1. [Install Chromium](https://www.raspberrypi.org/forums/viewtopic.php?t=121195)

1. Install all required modules:
    ````
    sudo apt-get install --no-install-recommends xinit xserver-xorg xserver-xorg-video-fbdev x11-xserver-utils matchbox unclutter
    ````
  

1. Register your touchscreen to X11 by creating a new config:
    ````
    sudo nano /usr/share/X11/xorg.conf.d/99-fbdev.conf
    ````

    - If your touchscreen is connected with HDMI, paste the following code:  
      _Use this if you're using the Official Pi Touchscreen_

       ````
       Section "Device"
         Identifier "touchscreen"
         Driver "fbdev"
         Option "fbdev" "/dev/fb0"
       EndSection
       ````

    - Otherwise, paste the following code:

       ````
       Section "Device"
         Identifier "touchscreen"
         Driver "fbdev"
         Option "fbdev" "/dev/fb1"
       EndSection
       ````

   Save and exit (`CTR-O`, `enter` and `CTR-X`)

1. Allow X11 to run as anybody by running the following command:

   ````
   sudo sed -i 's/allowed_users=console/allowed_users=anybody/' /etc/X11/Xwrapper.config
   ````

1. Get the TouchUI boot files:		 1. Get the TouchUI boot files:
   ````		    ````
   wget -P /home/pi/ https://github.com/BillyBlaze/OctoPrint-TouchUI/archive/autostart.zip		+   git clone https://github.com/BillyBlaze/OctoPrint-TouchUI-autostart.git ~/TouchUI-autostart/
   unzip -d /home/pi/ /home/pi/autostart.zip		
   ````		    ````
 		 
1. Copy service file and register it as auto boot:		 1. Copy service file and register it as auto boot:
   ````		    ````
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.init /etc/init.d/touchui		+   sudo cp ~/TouchUI-autostart/touchui.init /etc/init.d/touchui
   sudo chmod +x /etc/init.d/touchui		    sudo chmod +x /etc/init.d/touchui
   sudo cp ~/OctoPrint-TouchUI-autostart/touchui.default /etc/default/touchui		+   sudo cp ~/TouchUI-autostart/touchui.default /etc/default/touchui
   sudo update-rc.d touchui defaults		    sudo update-rc.d touchui defaults
   ````

1. Reboot
  - You can also safely remove ``autostart.zip``. Do __not__ remove the directory ``~/OctoPrint-TouchUI-autostart`` and if you change the path of this directory then edit the file ``/etc/default/touchui`` with the new path.
  - Don't forget to turn on __Touchscreen mode__ in the TouchUI Setting dialog to enhance performance.
    
  - Troubleshooting:
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)
    - [Webcam image not working](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#webcam-image-not-working)