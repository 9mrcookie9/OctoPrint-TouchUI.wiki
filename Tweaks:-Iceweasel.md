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