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

## To write Krescue to eMMC or SD

While runninh on the target use:

```
curl -sfL dl.khadas.com/.mega | sh -s - -Y VIM3 > /dev/mmcblk?
```
Where replace ``` /dev/mmcblk? ``` with the device for `eMMC` or `SD` as identified by the previous command.

This command can also used to write Krescue to `SD Card` from a linux host by replacing `/dev/mmcblk?` with `/dev/sdX` (e.g. `/dev/sdc`) where `sdX` is thedevice corresponding to the SD Card.

