# FAQ (Linux)

## I have a "ghost cursor" (constantly alternating cursor position)
This occurs because another program is reading the tablet at the same time as OpenTabletDriver. ([#68](https://github.com/InfinityGhost/OpenTabletDriver/issues/68))
##### Temporarily disable the `wacom` module
  1. Run `sudo rmmod wacom`
  > This will disable the module until your modules are reloaded, ex: on restart, other power events.
##### Permanently disable the `wacom` module
  1. Add this line to `/etc/modprobe.d/blacklist.conf` (create if it doesn't exist)
```
blacklist wacom
```
  2. Run `sudo rmmod wacom`
  > Note: this will make the wacom drivers no longer function
## The driver fails to open the tablet (DeviceIOException)
This occurs because you lack the permissions to open a device stream. This can be fixed via the following fixes:
##### Simple fix; requires you to type your password every time
  1. Run OpenTabletDriver as root (sudo)
##### Permanent fix; requires modifying system files `(etc/udev)`
  1. Open `/etc/udev/rules.d/30-tablet.rules` as root with a text editor
  2. Depending on your tablet, use this template to add a new line to the file

`
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="[vendorId]", ATTRS{idProduct}=="[productId]", MODE="0660", GROUP="users"
`

  3. Replace `[vendorId]` and `[productId]` with the equivalent in the tablet's `.xml` in the `OpenTabletDriver/Configurations` directory. You must convert the value from the decimal value to its hexadecimal equivalent.
  4. Save the file.
  5. Run `udevadm control --reload` as root to reload the new permissions
  6. Check to make sure your user is part of the `users` group
     - Run `groups [username]` to check what groups you are a member of.
     - Run `usermod -a -G users [username]` to add yourself if needed.

## Notice for UCLogic tablet owners
If your tablet is listed in [this file](https://github.com/DIGImend/digimend-kernel-drivers/blob/master/hid-ids.h) it is likely that the `hid-uclogic` module will take priority over OpenTabletDriver. The easiest way to bypass this is follow the same process as getting rid of the ghost cursor, replacing `wacom` with `hid-uclogic`.
> Note: blacklisting the hid-uclogic module may result in weird results, and some tablets may no longer be initialized properly.