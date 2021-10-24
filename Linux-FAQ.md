**This is out of date, and will be removed as of the v0.6.0 release. The updated wiki can be found [here](https://opentabletdriver.net/Wiki).**

## I have a "ghost cursor" (constantly alternating cursor position)

This occurs because another program is reading the tablet at the same time as OpenTabletDriver. ([#68](https://github.com/InfinityGhost/OpenTabletDriver/issues/68))

1. Run the following script

```sh
echo "blacklist wacom" | sudo tee -a /etc/modprobe.d/blacklist.conf
sudo rmmod wacom
```

> Note: This will make the wacom drivers no longer function

## The driver fails to open the tablet (DeviceIOException)

This occurs because the current user lacks the permissions to open a device stream.

##### Permanent fix; requires modifying system files `(etc/udev)`

This fix assumes that you have the `dotnet-sdk` and `git` packages installed. If it's not installed, install it through your package manager.

1. Run the following script

```sh
git clone https://github.com/InfinityGhost/OpenTabletDriver-udev.git
cd OpenTabletDriver-udev
git submodule update --init --remote
./build.sh
sudo mv ./build/99-opentabletdriver.rules /etc/udev/rules.d/99-opentabletdriver.rules
sudo udevadm control --reload-rules
cd ..
rm -rf OpenTabletDriver
rm -rf OpenTabletDriver-udev
```

2. Replug your tablet and re-detect in OpenTabletDriver if it hasn't already

> Note: This script cleans up, so nothing *should* be left over given you execute all commands.

## Poor performance with NVIDIA GPU drivers

- Disable `Force full composition pipeline`

## Address already in use

- Reboot your PC. This happens typically after a kernel or package update.

## ArgumentOutOfRangeException: Value [0-15]

1. Run the following script

```sh
echo "blacklist hid_uclogic" | sudo tee -a /etc/modprobe.d/blacklist.conf
sudo rmmod hid_uclogic
```

2. Replug your tablet and re-detect in OpenTabletDriver if it hasn't already

## Daemon crashes with "Neither Wayland nor X11 were detected"

##### X11 & systemd

> Note: This is just a quick and dirty fix to get OpenTabletDriver running.
> 
> Your `.xinitrc` is likely configured improperly and the `DISPLAY` environment variable isn't set for systemd.
> Proper configuration for the `.xinitrc` file can be found [here](https://wiki.archlinux.org/index.php/Xinit#Configuration).

1. Create an override file
```sh
# Opens with whatever program is set to $EDITOR
systemctl --user edit opentabletdriver.service
```
2. Add this block below the first 2 lines of the file, then save and exit.
```
[Service]
Environment=DISPLAY=:0
```
3. Run the following
```sh
systemctl --user daemon-reload
systemctl --user restart opentabletdriver.service
```

## Failed to initialize virtual tablet/pointer

##### EACCES

```sh
sudo chmod 0666 /dev/uinput
```

##### ENODEV

- Reboot. Your kernel has likely been updated or some component of uinput has been modified requiring a reboot.

##### ENOENT

- Make sure your kernel was built with uinput.
```
INPUT_UINPUT=y
```

## Did a fix not work?

[Open an issue ticket](https://github.com/InfinityGhost/OpenTabletDriver/issues/new/choose), or [join the development Discord](https://discord.gg/P3GYdUS) and ask around.
