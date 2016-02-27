# Boots to Blackscreen
X.org still thinks your HDMI (or analog) port is the main output for your display. So we need tell it to output the display to your new touchscreen:

1. Run ``sudo nano /etc/X11/xorg.conf.d/99-fbdev.conf``
1. Paste the following code:

    ```
    Section "Device"  
      Identifier "myfb"
      Driver "fbdev"
      Option "fbdev" "/dev/fb1"
    EndSection
    ```
1. Save & Exit (CTR-O, ENTER, CTR-X)
1. Run  ``sudo chmod +x /etc/X11/xorg.conf.d/99-fbdev.conf``
1. Reboot


# Calibration
1. Stop TouchUI with ``sudo service touchui stop``
2. Run ``curl -sLS https://apt.adafruit.com/add | sudo bash``
3. Run ``sudo apt-get install -y xinput-calibrator``
4. Run ``sudo rm /etc/X11/xorg.conf.d/99-calibration.conf`` (ignore this step if not found)
5. Run ``FRAMEBUFFER=/dev/fb1 startx & DISPLAY=:0.0 xinput_calibrator``
6. Follow the calibration steps
7. After you completed step 6, pay attention to your command line, because it will show a wall of text with at the bottom instructions, please copy ``Section`` until ``Endsection`` and follow step 7
8. Run ``sudo nano /etc/X11/xorg.conf.d/99-calibration.conf`` and replace the file with the copied ``Section`` code from step 6.
9. Save (CTR-O, Enter, CTR-X)
10. Reboot


# Inverted touch Y/X axis
1. Make sure you followed the [Calibration](#calibration) part first!
2. Edit the calibration file you made ``sudo nano /etc/X11/xorg.conf.d/99-calibration.conf``
3. Add the following line before the ``EndSection`` that you copied from the calibration:

    For inverting horizontal axis
    ````
    Option "InvertX" "true"
    ````

    For inverting vertical axis
    ````
    Option "InvertY" "true"
    ````

# Webcam image not working
1. Download and install the plugin [SnapStream](http://plugins.octoprint.org/plugins/snapstream/) (also available in the plugin manager)
1. Configurate the settings (remember do not link the MJPEG file but to a static JPEG, the plugin will reload the image rather then streaming)