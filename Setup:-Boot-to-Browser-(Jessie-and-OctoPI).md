# WORK IN PROGRESS - NOT A FUNCTIONAL GUIDE YET!

-------
#### It's not recommended to use a single-core Raspberry Pi with OctoPrint and a touchscreen. The single-core processor is only recommended for running OctoPrint. Attaching third-party equipment (e.g. camera or touchscreen) can result in failing prints or slow performance.
-------

1. Make sure you've installed OctoPrint and installed TouchUI from the 'Plugins Manager'.

1. Make sure you've your touchscreen working by installing the required drivers.

1. Get the TouchUI boot files + install scripts:
   ````
   git clone https://github.com/BillyBlaze/OctoPrint-TouchUI-autostart.git ~/TouchUI-autostart/
   ````

1. Run the install helper
   ````
   sudo ~/TouchUI-autostart/helpers/install
   ````