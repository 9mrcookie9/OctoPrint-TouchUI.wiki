Install via the bundled [Plugin Manager](https://github.com/foosel/OctoPrint/wiki/Plugin:-Plugin-Manager)
or manually using this URL:

    https://github.com/BillyBlaze/OctoPrint-TouchUI/archive/master.zip

## RaspberryPi + Touchscreen

**Automatically boot into fullscreen mode**

1. **IceWeasel:**
  1. [Make sure you boot to Desktop](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
  1. [Autostart OctoPrint](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian)
  1. run ``sudo apt-get install iceweasel``
  1. run ``sudo nano /etc/xdg/lxsession/LXDE-pi/autostart``
  1. Insert ````@iceweasel "http://localhost:5000/#touch"```` to the list
  1. Now press ``Ctrl+X``, then ``Y`` and ``enter`` to save the changes
  1. Open ``Iceweasel `` (To open Iceweasel goto Applications > Internet)
  1. Type in about:config in the address field and hit enter. Now find the ``browser.sessionstore.resume_from_crash`` line and double click to change it to false.
  1. Go into fullscreen mode
  1. Reboot and iceweavel should connect directly and in fullscreen