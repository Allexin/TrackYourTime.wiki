#[Install chrome tracker](./Install-chrome-tracker)([en](./Install-chrome-tracker)|[ru](./%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%82%D1%80%D1%8D%D0%BA%D0%B5%D1%80%D0%B0-%D0%B2-Chrome))  
Chrome tracker - TrackYourTime Chrome Extensions which allow collect more detailed information about your activity in chrome browser.  
It's impossible to install this extensions from chrome extensions web store, because published extensions has limitations which ruin this extension functions. maybe later we fix it. But for now you can install this extension only manually.  

Installations steps:  
1. Open chrome/chromium browser  
2. Go to Settings->Extensions  
3. Set checkbox "Developer mode"  
4. Click on "Load unpacked extensions..."  
5. Locate TrackYourTime folder in your system  
6. Select folder "data/app_predef/chrome_extension"*  

That's it. Now TrackYourTime will collect information about visited sites.  
**Remember! If you set checkbox "Allow in incognito" -  TrackYourTime save all visited sites even if you in incognito mode! Do not set this checkbox!**

* In case of  Mac OS X folder data located inside bundle and extension can;t be loaded directly from bundle. You need to open Applications folder in Finder, find TrackYourTime.app, click right mouse button and select "Show Package Content", go to "Content/MacOS/data/app_predef" and copy folder "chrome_extension" in any location outside bundle. After that use installation instruction as normal to load extension from this folder.  