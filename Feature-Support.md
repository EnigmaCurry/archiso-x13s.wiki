This page details currently supported features on X13s, as well as their upstream status.


### sc8280xp SoC features
Features found on all devices featuring a given SoC

|                  | sc8280xp          | 
|------------------|:-----------------:|
| AICv2            | N/A               |
| DART             | ?                 | 
| ARM PMU          | ?                 | 
| cpufreq          | linux-x13s        | 
| cpuidle          | linux-x13s        | 
| System suspend   | linux-x13s        | 
| UART             | ?                 | 
| Watchdog         | ?                 | 
| PCIe             | ?                 | 
| I<sup>2</sup>C   | ?                 | 
| GPIO             | ?                 | 
| USB-PD           | linux-firmware    |
| WiFi             | linux-firmware    |
| 3.5mm jack       | WIP               |
| Power management | see notes         | 
| NVMe             | 5.19              | 
| SPI              | ?                 | 
| SPI NOR          | ?                 | 
| Primary display  | linux-x13s        |
| Touchscreen      | see notes         |
| DCP              | ?                 | 
| DP Alt Mode      | see notes         | 
| USB2             | 5.19              | 
| USB3             | 5.19              | 
| SMC              | ?                 | 
| SPMI             | ?                 | 
| RTC              | ?                 | 
| SEP              | ?                 | 
| Bluetooth        | see notes         |
| Video Decoder    | WIP               | 
| Video Encoder    | WIP               | 
| GPU              | WIP               | 
| Neural Engine    | ?                 | 

### Audio
Not yet working. We only have the machine driver, we do not have the dts bits.

### Power
To get power management and battery working fully you need the following dependencies which are available in the AUR:
- [qrtr](https://aur.archlinux.org/packages/qrtr-git)
- [pd-mapper](https://aur.archlinux.org/packages/pd-mapper-git)

`sudo systemctl enable --now pd-mapper`

### Bluetooth
There is no support yet for the built-in BT module, but you can get a [BT dongle](https://www.amazon.com/dp/B009ZIILLI) and install the firmware from the AUR:
- [bcm20702a1-firmware](https://aur.archlinux.org/packages/bcm20702a1-firmware)

(Other dongles will likely require different firmware)

### DP Alt Mode
Should mostly Just Work with linux-x13s kernel, but if you use GNOME:
- https://gitlab.gnome.org/GNOME/mutter/-/merge_requests/2577/diffs?commit_id=642791673c345bd1432f97d6b7c5e4632e01f2fd

Wayland users, keep in mind:
- https://gitlab.gnome.org/GNOME/mutter/-/issues/2398

(Untested is Robert's idea to blacklist msm from atomic)

### Touch screen
Apparently there is a probe defer issue to get touch screen bound to i2c_hid_of driver. To workaround:
`echo 1-0010 | sudo tee /sys/bus/i2c/drivers/i2c_hid_of/bind`
