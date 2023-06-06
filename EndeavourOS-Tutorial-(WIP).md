EndeavourOS is a cool Arch-based distro.

You can read about it here: https://endeavouros.com/

They support ARM64, too. So let's see if we can get their installer script running on an X13s. For now, I think Windows is handy to keep around for firmware updates and webcam use, so I want a to keep a small Windows partition and dual-boot EndeavourOS with systemd-boot.


1. On another Linux box, download the [archiso installer](https://github.com/ironrobin/archiso-x13s/releases/tag/20230510).
2. Flash a USB Stick with the installer `dd bs=4M if=archlinuxarm-YYYY.MM.DD-aarch64.iso of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
3. Jack the USB into the X13s and boot it. Press F12 when you see the Lenovo logo appear and select your USB device to start.
4. 