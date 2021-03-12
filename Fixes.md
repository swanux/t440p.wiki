### WiFi and Bluetooth
- For WiFi/Bluetooth you have to buy a macOS compatible network card (or you can use USB adapters). Otherwise you can check this guide (I can confirm, it works perfectly!) -> [Check here](https://notthebe.ee/airport.html)
- You'll need to have an unlocked BIOS -> [Check here](https://notthebe.ee/Removing-the-Wi-Fi-Whiteslit-on-Haswell-Thinkpads-T440p-W540-T540-etc.html) (or ask for help on bios mods, Dudu2002 recommended)
- You may also be able to use the default network card [see more here](https://github.com/OpenIntelWireless/IntelBluetoothFirmware).
- Or you can use a DW1820A / DW1560 card

### Dock problems
- Use your mini DP instead of the dock's display output. Keep your dock's display output free. Reference [here](/../../issues/1#issuecomment-660651049)
- To fix sleep problems when no external display is attatched to the dock, check [here](https://github.com/swanux/t440p/issues/2#issuecomment-667629213)

### Alps Touchpad (from T450)
- You can use the driver from Tools/alps_driver.zip (available [here](https://raw.githubusercontent.com/swanux/t440p/master/Tools/alps_driver.zip)) instead of the default kext.