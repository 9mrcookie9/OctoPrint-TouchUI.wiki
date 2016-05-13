# DEPRECATED

_This will boot your Pi to the Raspbian desktop and open Iceweasel from there into fullscreen mode_

  1. [Make sure you boot to Desktop](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
  1. Make sure you're up-to-date with packages:

     ````
     sudo apt-get update
     sudo apt-get upgrade
     ````
  1. run ``sudo apt-get install iceweasel``
  1. run ``sudo nano /etc/xdg/lxsession/LXDE-pi/autostart``
  1. Insert ````@iceweasel "http://localhost:5000/"```` to the list
  1. Now press ``Ctrl+X``, then ``Y`` and ``enter`` to save the changes
  1. Open ``Iceweasel `` (To open Iceweasel goto Applications > Internet)
  1. Type in about:config in the address field and hit enter. Now find the ``browser.sessionstore.resume_from_crash`` line and double click to change it to false.
  1. Go into fullscreen mode
  1. Reboot and iceweavel should connect directly and in fullscreen