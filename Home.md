Welcome to the github-quick-launcher-extension wiki!

# How to add an extension to chrome using developer mode
1. Unarchive the `.zip` file. The directory must consist of an file named `manifest.json`. This directory holding the manifest file can be added as an extension in developer mode in its current state.
2. Open the Extension Management page by navigating to `chrome://extensions`.
   - Alternatively, open this page by clicking on the **Extensions** menu button and selecting **Manage Extensions** at the bottom of the menu.
   - Alternatively, open this page by clicking on the **Chrome menu**, hovering over More Tools then select Extensions
3. **Enable Developer Mode** by clicking the toggle switch next to Developer mode.
4. Click the **Load unpacked** button and select the extension directory.

![Chrome extensions](https://wd.imgix.net/image/BhuKGJaIeLNPW9ehns59NfwqKxF2/vOu7iPbaapkALed96rzN.png?auto=format&w=571)

# How to add an extension to firefox as a temporary add-on
1. Go to `about:debugging`
   - Alternatively, open **Firefox menu**->**More tools**->**Remote Debugging**
2. Click **This Firefox**
3. Click on **Load Temporary Add-on**
4. In the file picker, navigate to the directory containing the add-on files and select any file in the folder
5. Click "Open"

![](https://i.stack.imgur.com/96nIV.gif)

# Notes
**Chrome extension with developer mode will not disappear after reloading the chrome. But in firefox, it will disappear after reloading the firefox browser**
