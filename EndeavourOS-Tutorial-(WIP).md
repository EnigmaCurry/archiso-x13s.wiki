[EndeavourOS](https://endeavouros.com/) is a cool Arch-based distro.

They support ARM64, too. So let's see if we can get their installer script running on an X13s. For now, IMO, the Windows is handy to keep around for firmware updates and webcam use. I want a to keep a small Windows partition and dual-boot EndeavourOS with systemd-boot.


1. On another Linux box, download the [archiso installer](https://github.com/ironrobin/archiso-x13s/releases/tag/20230510).
2. Flash a USB Stick with the installer media `dd bs=4M if=archlinuxarm-YYYY.MM.DD-aarch64.iso of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
3. Jack the USB into the X13s and boot it. Press F12 when you see the Lenovo logo appear and select your USB device to start.
4. At this point you should have an arch linux shell. `ip a` should show a wireless adapter. Reboot if it doesn't.
5. Connect to the internet: 
    1. `iwctl`
    2. `station wlan0 connect <your-wifi-ssid>`
    3. `exit`
6. Sync datetime `timedatectl set-ntp true`
7. in pacman.conf:
    1. uncomment line: `#ParallelDownloads = 5` -> `ParallelDownloads = 5`
    2. add my repo in above the other repos, e.g., `core`
    ```
    [ironrobin-x13s]
    Server = https://github.com/ironrobin/x13s-alarm/releases/download/packages
    ```
8. Trust my gpg key:
```
pacman-key --recv-keys 6ED02751500A833A --keyserver pgp.mit.edu
pacman-key --lsign-key 6ED02751500A833A
```
9. Sync repos `pacman -Sy`
10. Prepare root partition on internal storage device:
    1. `parted /dev/nvme0n1`
    2. here is what mine looks like before (I removed the Windows recovery partition because i have it on another USB drive): 
    ![20230606_144137](https://github.com/ironrobin/archiso-x13s/assets/25991564/2551beec-68a8-43ac-ae46-0fb15370c3c2)
    3. Now make the root partition, e.g., since the last partition ends at 125GB and I want to use 100% of the free space (YOUR SITUATION MIGHT LOOK DIFFERENT, BE CAREFUL):
        1. `parted /dev/nvme0n1`
        2. `mkpart "root partition" ext4 125GB 100%`
        3. `quit`
        4. Create filesystem: `mkfs.ext4 /dev/nvme0n1p4`
11. Mount the root partition e.g., `mount /dev/nvme0n1p4 /mnt`




    
    

