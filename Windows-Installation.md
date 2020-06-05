## Windows
1. [Download the latest release](https://github.com/InfinityGhost/OpenTabletDriver/releases)
   - Make sure to download the correct version, this is commonly `OpenTabletDriver.win-x64.zip`
2. Extract the files into any directory, preferrably separated into its own clean space
3. Run `OpenTabletDriver.exe`

#### Tablet Specific Setup

###### Gaomon S620
<!-- Thanks to @Greeno#3515 on Discord -->
1. Download and set up OpenTabletDriver like normal
2. Install the [latest version](https://www.gaomon.net/Pen_Tablet/S620.html) of the Gaomon driver.
3. Once installed, ensure that the tablet functions with that driver.
4. Close the Gaomon driver from the taskbar tray.
   - If you're on Windows 10, uninstall the WinUSB program, can be found by search
5. Restart your PC.
6. After rebooting, plug in your tablet if it was not already
7. Start the Gaomon driver application, then kill it through the taskbar tray. 
8. Start OpenTabletDriver

###### XP-Pen G640
<!-- Thanks to @Skyborg#0894 on Discord -->
1. Download and set up OpenTabletDriver like normal
2. Open `Device Manager`
3. Select `view` -> `Devices By Connection`
4. Find `PenTablet HID` or `VEIKK Device`
5. Right click and select `Uninstall Device` for each of these if they exist
6. Ensure that hovering your pen doesn't cause cursor movement.
   - If it still moves your cursor, some more cleaning is required.
7. Install the official XP-Pen drivers and ensure the tablet works with the official driver.
8. Open `Task Manager` -> `Start-up` and disable `Pentablet Service` and `Pentablet`
9. While still in `Task Manager`, go to `Processes` and kill `Pentablet Service` and `Pentablet`
   - Do the same in the details tab
10. Start OpenTabletDriver