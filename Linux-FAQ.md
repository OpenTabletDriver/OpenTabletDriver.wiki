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
This occurs because you lack the permissions to open a device stream.
##### Permanent fix; requires modifying system files `(etc/udev)`
This fix assumes that you have the `dotnet-sdk` and `git` packages installed. If it's not installed, install it through your package manager.

1. Open a terminal and run this script
```bash
git clone https://github.com/InfinityGhost/OpenTabletDriver.git
git clone https://github.com/InfinityGhost/OpenTabletDriver-udev.git
cd OpenTabletDriver-udev
./build.sh
sudo mv ./build/30-opentabletdriver.rules /etc/udev/rules.d/30-opentabletdriver.rules
sudo udevadm control --reload-rules
cd ..
rm -rf OpenTabletDriver
rm -rf OpenTabletDriver-udev
```
> Note: This script cleans up, so nothing *should* be left over given you execute all commands.

## Notice for UCLogic tablet owners
If your tablet is listed in [this file](https://github.com/DIGImend/digimend-kernel-drivers/blob/master/hid-ids.h) it is likely that the `hid-uclogic` module will take priority over OpenTabletDriver. The easiest way to bypass this is follow the same process as getting rid of the ghost cursor, replacing `wacom` with `hid-uclogic`.
> Note: Blacklisting the hid-uclogic module may result in weird results, and some tablets may no longer be initialized properly.