## I have a "ghost cursor" (constantly alternating cursor position)

This occurs because another program is reading the tablet at the same time as OpenTabletDriver. ([#68](https://github.com/InfinityGhost/OpenTabletDriver/issues/68))

##### Temporarily disable the `wacom` module

1. Run `sudo rmmod wacom`

> This will disable the module until your modules are reloaded, ex: on restart, other power events.

##### Permanently disable the `wacom` module

1. Run the following commands

```sh
echo "blacklist wacom" | sudo tee -a /etc/modprobe.d/blacklist.conf
sudo rmmod wacom
```

> Note: This will make the wacom drivers no longer function

## The driver fails to open the tablet (DeviceIOException)

This occurs because the current user lacks the permissions to open a device stream.

##### Permanent fix; requires modifying system files `(etc/udev)`

This fix assumes that you have the `dotnet-sdk` and `git` packages installed. If it's not installed, install it through your package manager.

1. Open a terminal and run this script

```sh
git clone https://github.com/InfinityGhost/OpenTabletDriver-udev.git
cd OpenTabletDriver-udev
git submodule update --init --remote
./build.sh
sudo mv ./build/30-opentabletdriver.rules /etc/udev/rules.d/30-opentabletdriver.rules
sudo udevadm control --reload-rules
cd ..
rm -rf OpenTabletDriver
rm -rf OpenTabletDriver-udev
```

> Note: This script cleans up, so nothing *should* be left over given you execute all commands.

## Poor performance with NVIDIA GPU drivers

- Disable `Force full composition pipeline`

## Address already in use

- Reboot your PC. This happens typically after a kernel or package update.

## ArgumentOutOfRangeException: Value [0-15]

- Build and install the udev rules with the script above.

## Daemon crashes with "Neither Wayland nor X11 were detected"

##### X11 & systemd

> Note: This is just a quick and dirty fix to get OpenTabletDriver running.
> Future updates will override this file and you will have to repeat this process after each update.
> 
> Your `.xinitrc` is likely configured improperly and the `DISPLAY` environment variable isn't set for systemd.
> Proper configuration for the `.xinitrc` file can be found [here](https://wiki.archlinux.org/index.php/Xinit#Configuration).

1. Open the user unit with an editor
```sh
# Opens with whatever program is set to $EDITOR
sudo -e /usr/lib/systemd/user/opentabletdriver.service
```
2. Add this to the end of the `[Service]` block in the file and save
```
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