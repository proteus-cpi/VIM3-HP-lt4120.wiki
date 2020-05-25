VIM3 Krescue related commands for easy lookup.

## print info about the board

While on the board running linux

```
curl -sfL dl.khadas.com/.mega | sh -s - -i
```

Produces outputs like:

```
[i] DEVICE INFO
[i] BOARD NAME: VIM3
[i] eMMC      : /dev/mmcblk0
[i] SD card   : /dev/mmcblk1

```

Also to "test" where it will be written, use:
```
khadas@Khadas:~$ curl -sfL dl.khadas.com/.mega | sh -s - -i > /dev/mmcblk0
[i] DEVICE INFO
[i] BOARD NAME: VIM3
[i] eMMC      : /dev/mmcblk0
[i] SD card   : /dev/mmcblk1
[i] OUTPUT    : /dev/mmcblk0  (eMMC)
```
This doe not actually write; but just identifies where (eMMC/SD) image will be written if ```> /dev/mmcblk0``` were used as target.

## Erase eMMC

Follow the instructions here

[https://docs.khadas.com/vim3/HowtoEraseEMMC.html](https://docs.khadas.com/vim3/HowtoEraseEMMC.html)

## To write Krescue to eMMC or SD

While runninh on the target use:

```
curl -sfL dl.khadas.com/.mega | sh -s - -Y VIM3 > /dev/mmcblk?
```
Where replace ``` /dev/mmcblk? ``` with the device for `eMMC` or `SD` as identified by the previous command.

This command can also used to write Krescue to `SD Card` from a linux host by replacing `/dev/mmcblk?` with `/dev/sdX` (e.g. `/dev/sdc`) where `sdX` is thedevice corresponding to the SD Card.

## To write an image to eMMC or SD

First list the images available online:

```
curl -sfL dl.khadas.com/.mega | sh -s - -l
```

Produces the list:

```
# curl -jkfL https://dl.khadas.com/Firmware/Krescue/images
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   254  100   254    0     0    258      0 --:--:-- --:--:-- --:--:--   258
100  8738    0  8738    0     0   7069      0 --:--:--  0:00:01 --:--:--  7069
VIM1.Android.Pie_V200317.emmc.kresq
VIM1.Android.TV.v2.0-20200130.DEBUG.SC.emmc.kresq
VIM1.Android_Nougat_V180619.emmc.kresq
...
...
VIMx.OpenWrt.19.07.2.servers.v0.62.emmc.kresq
VIMx.OpenWrt.19.07.2.servers.v0.63.emmc.kresq
VIMx.UBOOT.mainline.emmc.kresq
VIMx.Ubuntu-xfce-bionic_Linux-4.9_arm64_V20190917.emmc.kresq
VIMx.Ubuntu-xfce-bionic_Linux-4.9_arm64_V20191231.emmc.kresq
VIMx.Ubuntu.mainline.5.5.xfce.bionic.test.emmc.kresq
VIMx.Volumio.last.emmc.kresq
```
Then issue (e.g.)

```
sudo -s
curl -s https://dl.khadas.com/.mega | sh -s - -Y VIM3 VIMx.Ubuntu-xfce-bionic_Linux-4.9_arm64_V20191231.emmc.kresq > /dev/mmcblk0

```
Where `/dev/mmcblk0` is the device corresponding to eMMC ( detected by the -i command for e.g.).

* While running on target use `/dev/mmcblk1` to write to SD card.
* `sudo -s` is required as otherwise access is denied

### Command to download and write image to a device

```
curl -jkL <gzipped image URL> -o- | gzip -dc | sudo dd conv=sync of=/dev/YOUR_SD_CARD
```

## Enable WiFi in Krescue


From the khadas forum:

-----------------------------------------------------------
yes ! i will make WIFI GUI soon

but shell and command line works always

CLIENT/STATION MODE
```
wifi.config WIFI_NAME WIFI_PASSWORD
wifi.client
SERVER/AP mode

wifi.ap
OTHER

wifi.on
wifi.off
wifi.status
```
--------------------------------

But fails with:
```
root@Krescue:/# wifi.config SINGTEL-0DD9 0002347225
grep: /etc/wifi.net.conf: No such file or directory
[i] reset config
[i] wifi.config ADD net: "SINGTEL-0DD9", password: "0002347225", prio: 10, disabled: 0 >> /etc/wifi.net.conf
root@Krescue:/# wifi.client
[i] stop wifi by wlan: wlan0
[w] not found firmwares
# mkdir -p /tmp/wifi_fw_scan
# mount /dev/mmcblk1p1 -o ro /tmp/wifi_fw_scan
```