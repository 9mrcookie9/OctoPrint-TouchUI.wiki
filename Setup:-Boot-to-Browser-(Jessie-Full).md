#### This is a guide for Debian Jessie
Follow [this guide](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Boot-to-Browser-(OctoPi-or-Jessie-Light)) for OctoPi or Jessie Light.

-------

#### It's not recommended to use a single-core Raspberry Pi with OctoPrint and a touchscreen. The single-core processor is only recommended for running OctoPrint. Attaching third-party equipment (e.g. camera or touchscreen) can result in failing prints or slow performance.
#### Before starting with this guide, make sure you've installed OctoPrint and installed TouchUI from the 'Plugins Manager'.

-------

## Fresh install
1. [Make sure you've expanded your file system](https://www.raspberrypi.org/documentation/configuration/raspi-config.md).
1. [Make sure you boot to the command line](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
1. Make sure you're up-to-date with packages:

   ````
   sudo apt-get update
   ````
1. Install X.org and stuff:

   ````
   sudo apt-get install matchbox xinit x11-xserver-utils unclutter chromium-browser
   ````

1. Allow X11 to run as anybody by running the following command:  
   **Ignore this step if it fails**  

   ````
   sudo sed -i 's/allowed_users=console/allowed_users=anybody/' /etc/X11/Xwrapper.config
   ````

1. Get the TouchUI boot files:
   ````
   git clone https://github.com/BillyBlaze/OctoPrint-TouchUI-autostart.git ~/TouchUI-autostart/		
   ````
 		 
1. Copy service file and register it as auto boot:
   ````
   sudo cp ~/TouchUI-autostart/touchui.init /etc/init.d/touchui
   sudo chmod +x /etc/init.d/touchui
   sudo cp ~/TouchUI-autostart/touchui.default /etc/default/touchui
   sudo update-rc.d touchui defaults
   ````

1. Test if your kernel can run Chromium by running the following command:  
   ````
   chromium-browser
   ````

   - If you get the following error, you need to upgrade your kernel to the latest version, [follow these extra steps](#upgrading-your-kernel).
      ````
      /usr/lib/chromium-browser/chromium-browser: symbol lookup error: /usr/lib/chromium-browser/chromium-browser: undefined symbol: mmal_vc_init_fd
      ````

   - If you get the following error, you can proceed to step 9:  
      ````
      [..] Gtk: cannot open display:
      ````

1. Reboot
  - Do __not__ remove the directory ``~/TouchUI-autostart`` and if you change the path of this directory then edit the file ``/etc/default/touchui`` with the new path.
    
  - Troubleshooting:
    - [Boots to Blackscreen](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#boots-to-blackscreen)
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)
    - [Webcam image not working](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#webcam-image-not-working)

-------
## Upgrade from Iceweasel / KWEB
1. Install Chromium

   ````
   sudo apt-get install chromium-browser
   ````
1. Remove the old autostart files:

   ````
   rm -rf ~/OctoPrint-TouchUI-autostart/
   ````
1. Continue on to [Fresh install](#fresh-install) and skip to step 5.

-------
## Upgrading your kernel:

1. Run:  
   ```
   sudo apt-get upgrade
   sudo apt-get install rpi-update
   ```

2. Run:  
   ```
   sudo rpi-update
   ```

3. Reboot:  
   ```
   sudo reboot
   ```