# Getting Started

This page is dedicated to getting your keyboard running as quickly as possible. It is assumed that the keyboard is fully assembled and ready to flash.

## Flashing

First, go to the [Releases](https://github.com/jacob-w-gable/alpha_centauri/releases) page and download the latest firmware. There will be two files: `alpha_centauri_default_left.uf2` and `alpha_centauri_default_right.uf2`. The former gets flashed to the left keyboard half, and the latter gets flashed to the right side. 

Once you have obtained the firmware, you must plug in the microcontroller and put it into flash mode. For most rp2040-based boards (such as the Elite-Pi), it will already be in flash mode from the manufacturer. If you need to flash it again later, you can put it back into flash mode by double-pressing the reset button (or quickly shorting RUN with GND twice). 

In flash mode, the microcontroller will mount to your computer as a storage device called `RPI-RP2`, or something similar. On most operating systems, this happens automatically. To install the firmware, simply copy the `uf2` file that corresponds with the side of the keyboard you are currently flashing onto the storage device. It will then automatically unmount itself and reboot. 

Now, do the same process for the other half of the keyboard, and you are done! You can connect the keyboard to the computer using either side of the keyboard. 

## Troubleshooting

In some cases, the rp2040 might not mount automatically. In such a case, if you are on a Unix-based system, you can still mount it manually. 

To do so, first find the name of the drive. Run `lsblk`, and search for a drive with a single partition of size 128M:

```bash
❯ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS 
...
sdd           8:48   1   128M  0 disk 
└─sdd1        8:49   1   128M  0 part 
...
```

In my case, it's called `/dev/sdd1`. 

Now, you can use `udiskctl` to mount the drive:

```bash
❯ udisksctl mount -b /dev/sdd1
Mounted /dev/sdd1 at /media/jacob/RPI-RP2
```

Now, you can continue with the standard mounting process of copying over your firmware:

```bash
❯ cp $HOME/Downloads/alpha_centauri_default_left.uf2 /media/$USER/RPI-RP2
```