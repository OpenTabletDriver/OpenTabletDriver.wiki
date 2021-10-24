**This is out of date, and will be removed as of the v0.6.0 release. The updated wiki can be found [here](https://opentabletdriver.net/Wiki).**

## DeviceIOException: Unable to open HID class device 

This exception occurs because the driver failed to acquire device stream data.

- Uninstall any tablet drivers that were previously installed.

## My cursor works fine on the desktop, but not in osu!

- Disable `Map raw input to osu! window` ingame

## My Gaomon/Huion tablet isn't detected, but is listed as supported

This is most commonly the result of manufacturer driver leftovers.

Perform **one** of the following

- **Recommended:** Use the [WinUSBCleanup](https://github.com/X9VoiD/WinUSBCleanup/releases/latest) script to automatically clean up leftovers.
- Perform cleanup [manually](#manual-cleanup).

### Manual Cleanup

- Open Device Manager and search for any of these devices.
  > It is easier to find these by ordering by connection, which is found under `View -> Devices by Connection`

- Gaomon HID
- Huion HID
- Graphics Tablet Device
- HID Tablet

Uninstall them and **check delete driver files when prompted**, then replug tablet

## Did a fix not work?

[Open an issue ticket](https://github.com/InfinityGhost/OpenTabletDriver/issues/new/choose), or [join the development Discord](https://discord.gg/P3GYdUS) and ask around.