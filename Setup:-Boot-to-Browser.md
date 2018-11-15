__WORK IN PROGRESS__  
Tested on: Stretch, Jessie and OctoPI  
[Feedback wanted!](https://github.com/BillyBlaze/OctoPrint-TouchUI/issues/254)

-------
#### It's not recommended to use a single-core Raspberry Pi with OctoPrint and a touchscreen. The single-core processor is only recommended for running OctoPrint. Attaching third-party equipment (e.g. camera or touchscreen) can result in failing prints or slow performance.
-------

1. Make sure you've installed OctoPrint and installed TouchUI from the 'Plugins Manager'.

1. Make sure you've your touchscreen working by installing the required drivers.

1. Get the TouchUI boot files + install scripts:
   ````
   git clone https://github.com/BillyBlaze/OctoPrint-TouchUI-autostart.git ~/TouchUI-autostart/
   ````

1. Checkout maintenance branch (TEMPORARY)
   ````
   cd ~/TouchUI-autostart/
   git checkout maintenance 
   ````

1. Run the install helper
   ````
   sudo ~/TouchUI-autostart/helpers/install
   ````

1. Done!
  - Troubleshooting:
    - [Boots to Blackscreen](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#boots-to-blackscreen)
    - [Calibration](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#calibration)
    - [Inverted Axis](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#inverted-touch-yx-axis)
    - [Webcam image not working](https://github.com/BillyBlaze/OctoPrint-TouchUI/wiki/Setup:-Troubleshooting#webcam-image-not-working)