## Windows

- Download and run the windows `picoforge_[version]_[arch]-setup.exe` installer from [latest release](https://github.com/librekeys/picoforge/releases/latest) and run the installer.

- Ensure Smart Card service is running:

```powershell
Get-Service SCardSvr | Start-Service
```

- Run the app as `Administrator` or it will not work correctly or fail to detect the device.

## macOS

- App has not been tested by me on macos and I cannot debug for it ( as I do not have a mac ), if someone is ready to help me, just open an issue or message me on the discord server.

- MacOS versions of the app have some issues right now, one of them being app stops responding when window is resized. While it can be fixed, I do not have access to a mac right now so contributions with the fixes are appreciated!

- No additional setup required. PC/SC framework is built-in.

## Linux

### Dependencies:

#### Some dependencies are required for app to run correctly on linux, install them using the following commands for your distro:

> [!NOTE]
> Not required for AppImage. Just make sure pcscd is enabled:
> `sudo systemctl enable --now pcscd`

- OpenSuse Tumbleweed:

```bash
sudo zypper install libwebkit2gtk-4_1-0 libsoup-3_0-0 libgtk-3-0 \
libpcsclite1 libhidapi-hidraw0 libsecret-1-0 \
gstreamer-plugins-base libavif16 libwebp7 libenchant-2-2 pcsc-tools

sudo systemctl enable --now pcscd
```

- Fedora:

```bash
sudo dnf install webkit2gtk4.1 libsoup3 gtk3 \
pcsc-lite pcsc-tools hidapi libsecret \
gstreamer1-plugins-base libavif libwebp enchant2

sudo systemctl enable --now pcscd
```

- Debian:

```bash
sudo apt update
sudo apt install libwebkit2gtk-4.1-0 libgtk-3-0 libsoup-3.0-0 \
libpcsclite1 pcscd pcsc-tools libhidapi-hidraw0 libsecret-1-0 \
gstreamer1.0-plugins-base libavif16 libwebp7 libenchant-2-2
```

- Arch:

```bash
sudo pacman -S webkit2gtk-4.1 gtk3 libsoup3 \
pcsclite pcsc-tools hidapi libsecret \
gst-plugins-base libavif libwebp enchant
```

### Installation:

- Download the DEB, RPM or AppImage file from the [latest release](https://github.com/librekeys/picoforge/releases/latest).

- AppImages do work, make sure you have `pcscd` installed and running for your distro for the app to work.

- Flatpaks are planned for future `BETA` versions of the apps.

- Install the DEB or RPM files using command line or `gnome-software` application.

- You must enable the Smart Card daemon service, or your pico-key will not be detected.

- Run the application now.




