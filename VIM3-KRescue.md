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
