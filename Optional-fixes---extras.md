### All Fn Keys

You can use [this](https://github.com/MSzturc/ThinkpadAssistant/releases) program to make everything perfect. By default volume & brightness controlls are working, with this application everything works.

### FHD Screen

If you have done the full HD (1920x1080) screen mod, it is recommended that you install [One Key HiDPI](https://github.com/xzhih/one-key-hidpi "One Key HiDPI").  This will mimic the "retina" display feature that many of Apple's newer laptops come with.

### UltraBay HDD (In case it doesn't work by default')

If you are using a HDD or SSD in place of the normal optical drive, you will need to install AHCIPortInjector.kext and AppleAHCIPort.kext into `Library/Extensions`.

`AHCIPortInjector.kext` fixes the `Disk not initialized` issue (disk cannot be read). `AppleAHCIPort.kext` fixes the disk being detected as an external drive (instead of internal).

### Customizing About This Mac

1. Open a Finder window, select `Go` from the menu bar and choose `Go to Folder`. Enter `~/Library/Preferences` and click `Go`.
2. Locate the file named `com.apple.SystemProfiler.plist`. Create two duplicates of this file, placing one of them in your **Originals** folder and the other in your **Modified** folder.
3. Navigate to your **Modified** folder and open `com.apple.SystemProfiler.plist` using a text editor of your choice.
4. Within this file, locate a string matching the model of Mac which is currently displayed in the 'About This Mac' window and replace it with any text of your choice. For example, 'iMac (Retina 5K, 27-inch, Late 2015)' becomes 'ThinkPad T440p (13-inch, 2014)'.
5. When all desired changes have been made, select the `File` menu and choose **Save**.
6. Return to `~/Library/Preferences` and copy the `com.apple.SystemProfiler.plist` file from your **Modified** folder into this directory. Enter your password when prompted and then click `Replace`.