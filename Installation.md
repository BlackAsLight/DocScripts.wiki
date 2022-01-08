Before you can install these scripts you need to download the necessary tools to run them. The tools required varies between browser and platform, so read the one that applies to you below then jump to the bottom of the page for [installation](Installation#installation) instructions.

## Desktop/Laptop
### Chrome, Microsoft Edge, Firefox, Opera Next, Dolphin Browser, and UC Browser
These users will need to install [TamperMonkey](https://www.tampermonkey.net/), or alike, on their browser, through however extensions are installed on said browser. If you can't figure it out or don't know how to then I'd recommend [YouTube](https://www.youtube.com/)-ing it as, I'd imagine, it's different for each one of these browsers.

### Safari
Safari users can download [TamperMonkey](https://www.tampermonkey.net/) from the App Store, but it isn't free like it is for other browsers, so a free alternative for Safari users is [MeddleMonkey](https://apps.apple.com/au/app/meddlemonkey/id1539631953?mt=12) or [Userscripts](https://apps.apple.com/au/app/userscripts/id1463298887). At the moment it's recommended you use [MeddleMonkey](https://apps.apple.com/au/app/meddlemonkey/id1539631953?mt=12) unless you also plan to install these scripts on your iOS device as well. In that case its recommended that you use [Userscripts](https://apps.apple.com/au/app/userscripts/id1463298887) as you'll be able to sync scripts and their versions across devices easily.

#### MeddleMonkey
Once installed, make sure you:
1. Open Safari.
2. Click Safari in the top left on the menu bar.
3. Click Preferences which will appear in the drop down menu.
4. Click Extensions in the new window that appeared,
5. And tick the checkbox (if not already ticked) for the [MeddleMonkey](https://apps.apple.com/au/app/meddlemonkey/id1539631953?mt=12) extension.
[MeddleMonkey](https://apps.apple.com/au/app/meddlemonkey/id1539631953?mt=12) should now be installed and activated on your Safari browser.

#### Userscripts
Once installed, make sure you:
1. Open the Userscripts app.
2. Click on Open Safari Preferences,
3. And tick the checkbox (if not already ticked) for the [Userscripts](https://apps.apple.com/au/app/userscripts/id1463298887) extension.
4. Then click the Change button and set its location to a new folder called something like "UserScripts" somewhere in your iCloud Drive.
[Userscripts](https://apps.apple.com/au/app/userscripts/id1463298887) should now be installed and activated on your Safari browser.

## Mobile
### Android
Android users will need to download the an app called [Kiwi Browser](https://play.google.com/store/apps/details?id=com.kiwibrowser.browser), which is available on the play store. Once the app is installed, open it and:
1. Search Chrome Extensions with whatever the default search engine is or your search engine of choice.
2. Select the Chrome Web Store option.
3. Search for [TamperMonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en) and select it from the list.
4. Hit the Add to Chrome button
[TamperMonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en) should now be installed on the [Kiwi Browser](https://play.google.com/store/apps/details?id=com.kiwibrowser.browser).

### iOS
iOS users will need to use the Safari browser for their iPhone or iPad and be on iOS 15 or later. What you'll want to do is:
1. Go into the App Store and search for [Userscripts](https://apps.apple.com/au/app/userscripts/id1463298887).
2. Download the app called Userscripts.
3. Once installed, open the Userscripts App and click "Set Userscripts Directory". Set it somewhere in your iCloud Drive so if you're using a Mac they can easily sync across.
3. Then exit the Userscripts App and go to the Settings App.
4. Select Safari.
5. Click Extensions.
6. The Userscripts app should be displayed there, and by default it should say that it's off.
7. Select it and toggle it on.
Now when you go to the Safari app, you should see a puzzle icon on the address bar, and when clicked on, you should see the Userscripts option listed there. Clicking it will open a new page that lets you control the installed scripts and enable/disable them by clicking on them. This bit does unfortunately seem to be buggy at the time of writing this in that it sometimes just has a loading page forever.

> It's recommended that, if you have a Mac, you install [Userscripts](https://apps.apple.com/au/app/userscripts/id1463298887) on it as well and go about installing the scripts there and having them sync over to here. To make sure that they sync go into the [Files](https://apps.apple.com/au/app/files/id1232058109) App and make sure that they are indeed downloaded to your iOS device.

## Installation
Once you have the necessary tools for these scripts to run on your desired platform.
1. Go to the [main page](https://github.com/BlackAsLight/DocScripts) of this repository on said device.
2. Select a folder (example Trading).
3. You should see files that end in `.user.js` on the page. (Example: View Trades.user.js *if you selected Trading from before*)
4. Select the one you wish to install and you should then see its source code on screen.
5. Click on the button that says Raw, around the top right of the screen. Mobile users will most likely need to click on three dots to display a View Raw button.
- Users using TamperMonkey or MeddleMonkey, it should take over and provide an installation button somewhere on screen. Hit it and you're done.
- Users using Userscripts
  - iOS: Select the puzzle icon and then Userscripts from the menu. When the page opens you should see a message that says "Userscript Detected: Tap to install". Tap it then scroll down and click install.
  - MacOS: Select the Userscript icon `</>` and you should see a message that says "Userscript Detected: Tap to install". Tap it then scroll down and click install.