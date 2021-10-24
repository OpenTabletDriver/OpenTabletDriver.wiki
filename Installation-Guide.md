**This is out of date, and will be removed as of the v0.6.0 release. The updated wiki can be found [here](https://opentabletdriver.net/Wiki).**

- [Windows](#windows)
  - [Installer](#installer)
  - [Portable](#portable)
- [Linux](#linux)
  - [Debian/Ubuntu Installation](#debianubuntu-installation)
  - [Arch Linux Installation](#arch-linux-installation)
  - [Gentoo Linux Installation](#gentoo-linux-installation)
- [MacOS (Experimental)](#macos-experimental)
  - [Portable or Install](#portable-or-install)

# Windows

Installation on Windows can be either portable or installed with the installer/auto-updater.

1. Install [**.NET 5 Desktop Runtime x64**](http://opentabletdriver.net/framework).
2. Follow either the [installer](#installer) or [portable](#portable) installation method.

## Installer

> **NOTE:** This method will soon be unsupported in v0.6 and onwards, as self updating will be implemented.

1. Download the [latest installer executable](https://github.com/InfinityGhost/OpenTabletDriver.Installer/releases)
    > This is found under the `Assets` expander, which may be collapsed. Click to open it.
2. Extract it to a whichever directory you wish, but do not forget where it is.
    > You will be using the installer/updater to launch OpenTabletDriver and keep up to date.
3. Run `OpenTabletDriver.Installer.exe`, and click `Install`.
4. Once installation is complete, click `Start`.

To relaunch OpenTabletDriver at any point after, just run the same `OpenTabletDriver.Installer.exe` file.

## Portable

> Note 1: You will not be notified of updates if you decide to go this route.

> Note 2: The portable version is sensitive to the working directory, do not launch it from the start menu!

1. Download the [latest release](https://github.com/InfinityGhost/OpenTabletDriver/releases): `OpenTabletDriver.win-x64.zip`
    > This is found under the `Assets` expander, which may be collapsed. Click to open it.
2. Extract to the folder you intend to use for portability.
3. Run `OpenTabletDriver.UX.Wpf.exe` in the directory you extracted it to.

To relaunch in the future, run that same executable.

# Linux

This varies between distributions, so this will only cover the distributions I officially maintain.

Other packaged distributions are linked in the [releases](https://github.com/InfinityGhost/OpenTabletDriver/releases).

## Debian/Ubuntu Installation

1. Download the [latest release](https://github.com/InfinityGhost/OpenTabletDriver/releases): `OpenTabletDriver.deb`
    > This is found under the `Assets` expander, which may be collapsed. Click to open it.
2. Download the the [latest Microsoft package repository package](https://packages.microsoft.com/config/): `packages-microsoft-prod.deb`
    > You can find the one you need by browsing through the index to your current distribution
3. Run the following in a terminal:
```sh
# Add the Microsoft Packages repository, use the URL related to your distribution
sudo dpkg -i packages-microsoft-prod.deb
# Install the .NET runtime
sudo apt update; sudo apt install -y apt-transport-https; sudo apt update
sudo apt install -y dotnet-sdk-5.0
# This will install the package, assuming you are in the correct directory
sudo apt install ./OpenTabletDriver.deb
# Reload the systemd user unit daemon
systemctl --user daemon-reload
# Enable and start the user service
systemctl --user enable opentabletdriver --now
```

## Arch Linux Installation

1. Use an AUR helper to install `opentabletdriver`
2. Run the following in a terminal:
```sh
# Reload the systemd user unit daemon
systemctl --user daemon-reload
# Enable and start the user service
systemctl --user enable opentabletdriver --now
```

## Gentoo Linux Installation
1. Add Guru overlay

	Layman: https://wiki.gentoo.org/wiki/Layman `# layman -a guru` and `# layman -s guru`

	eselect-repository: https://wiki.gentoo.org/wiki/Eselect/Repository `# eselect repository enable guru` and `emerge --sync guru`

2. Accept Keywords

  Edit `/etc/portage/package.accept_keywords`
  ```
  x11-drivers/OpenTabletDriver-bin ~amd64
  ```

3. Run `# emerge OpenTabletDriver-bin`

# MacOS (Experimental)

MacOS is a bit difficult to get working on newer versions, such as Catalina or Mojave due to some changes they made for security reasons.

If you are running an older version such as High Sierra, these can be skipped.

## Portable or Install

1. Download the [latest release](https://github.com/InfinityGhost/OpenTabletDriver/releases): `OpenTabletDriver.osx-x64.tar.gz`
2. Download and install the [.NET 5 Runtime](http://opentabletdriver.net/framework/)
3. Extract it, and drag the `OpenTabletDriver.app` into your applications folder.
4. Run the app.
