# FAQ (Windows)

## My XP-Pen tablet fails to open; DeviceIOException: Unable to open HID class device 
This was brought to attention by issue [#58](https://github.com/InfinityGhost/OpenTabletDriver/issues/58)

This exception occurs because the driver failed to acquire device stream data. This could be a number of issues causing this. Common fixes include:

- Installing the XP-Pen drivers alongside OpenTabletDriver
  1. Install the XP-Pen drivers
  2. Once installed, stop the XP-Pen drivers and disable any startup options.

If this doesn't work, [open an issue ticket](https://github.com/InfinityGhost/OpenTabletDriver/issues/new/choose). We are currently working on a fix to this issue that won't require the XP-Pen drivers, but as of right now it doesn't function correctly without them.