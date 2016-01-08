__This will boot your Pi instantly to a browser without any other nonsense__

1. [Make sure you boot to command line](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
1. Make sure you're up-to-date with packages:

   ````
   sudo apt-get update
   sudo apt-get upgrade
   ````
1. Install X.org, iceweasel and stuff

   ````
   sudo apt-get install matchbox x11-xserver-utils unclutter iceweasel
   ````
1. Create ~/start_iceweasel.xinit:
  - Run ``touch /home/pi/start_iceweasel.xinit``
  - Run ``nano /home/pi/start_iceweasel.xinit``
  - Save it with the following content:

    ````
    # run this script with 'xinit ./start_iceweasel.sh
    #!/bin/sh
    unclutter &
    matchbox-window-manager &
    iceweasel --url "http://localhost:5000/"
    ````
1. Edit /etc/rc.local
 - Run ``sudo nano /etc/rc.local``
 - Add ``sudo -H -u pi bash -c 'xinit ~/start_iceweasel.xinit'`` before ``exit 0``
 - Save (press Ctrl+X, then Y and enter to save the changes)
1. Reboot