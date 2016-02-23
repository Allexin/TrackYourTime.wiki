#[Install firefox tracker](./Install-firefox-tracker)([en](./Install-firefox-tracker)|[ru](./Установка-трэкера-в-Firefox))  

At this moment Firefox extension is under development.  
Tracker is fully functional but no all versions of Firefox supported and maybe GUI changes.  
In this case extension not signed yet and can't be installed in usual way.  
Installation steps:  
1. Start Firefox browser  
2. Navigate to about:config  
3. Read warning and press "Next"  
4. In search string type "xpi"  
5. Change field xpinstall.signatures.requierd from true to false bu double-click  
6. Open Add-ons menu  
7. Click on settings button  
8. Select "Install add-on from file"  
9. Locate file /data/app_predef/firefox_extension/TrackYourTimeFirefoxTracker.xpi and open it  
10. Restart Firefox browser  

* In case of  Mac OS X folder data located inside bundle and extension can;t be loaded directly from bundle. You need to open Applications folder in Finder, find TrackYourTime.app, click right mouse button and select "Show Package Content", go to "Content/MacOS/data/app_predef" and copy folder "firefox_extension" in any location outside bundle. After that use installation instruction as normal to load extension from this folder.  