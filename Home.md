### Partition related
Parted utility is generally available on most linux system and allows you to view the partition information.

```
$ sudo parted -l|more
Model: ATA ST500LT012-1DG14 (scsi)
Disk /dev/sda: 500GB
Sector size (logical/physical): 512B/4096B
Partition Table: msdos
Disk Flags: 

Number  Start   End    Size   Type      File system  Flags
 1      1049kB  538MB  537MB  primary   fat32        boot
 2      539MB   500GB  500GB  extended
 5      539MB   500GB  500GB  logical                lvm


Model: Linux device-mapper (linear) (dm)
Disk /dev/mapper/vgubuntu-root: 499GB
Sector size (logical/physical): 512B/4096B
Partition Table: loop
Disk Flags: 

Number  Start  End    Size   File system  Flags
 1      0.00B  499GB  499GB  ext4


Model: Linux device-mapper (linear) (dm)
Disk /dev/mapper/vgubuntu-swap_1: 1028MB
Sector size (logical/physical): 512B/4096B
Partition Table: loop
Disk Flags: 

Number  Start  End     Size    File system     Flags
 1      0.00B  1028MB  1028MB  linux-swap(v1)

```
You can insert and mount any additional USB drives / SD cards. so, make a folder for each of the partition and mount them
```
$ mkdir usb1
$ mount /dev/sdb1 usb1
$ mkdir usb2
$ mount /dev/sdb2 usb2
```
### Downloading and booting raspberry pi
For best stability, it is recommended to install and run a Raspberry Pi distributed kernel - https://github.com/raspberrypi/linux
Raspberry Pi 4 supports USB boot and network boot out of box, this means you can install an OS into hard drive or SSD directly.

### Supported hardware
* Raspberry Pi 4 series (BCM2711)
  * Raspberry Pi 4B
  * Compute Module 4
  * Raspberry Pi 400

* Raspberry Pi 3 (BCM2837/B0)
  * Raspberry Pi 3/3B/3B+
  * Compute Module 3

* Raspberry Pi 2 (Partial, BCM2837 model)

Presently, we have tested with Raspberry Pi 4B and it works very well.

### Installation
#### Overall process

* Upgrade EEPROM firmware (Only for Raspberry Pi 4 series)
* Partitioning and formatting
* Install OS and other essential software packages
* if required;chroot and post installation steps

#### Preparation
Check if you have everything listed here:

* A Raspberry Pi 2/3/4
* Installation media (SD card or USB drive)
* Network connectivity via Ethernet cable (for your Pi)
* A good enough SD Card reader which does not corrupt your SD card
* HDMI/MiniHDMI cable for attaching your Pi to a monitor
  Or a serial console connection. See Raspberry Pi GPIO for pinouts.
  Or you can ignore this if you want it to run completely headless.

You need to download a few files:
* Latest Raspberry EEPROM firmware (if you have a Pi4)[https://github.com/raspberrypi/rpi-eeprom/releases]
* Latest raspberry pi OS ARM64 tarball

#### Upgrade EEPROM (For Raspberry Pi 4 series)
 If you don't have a Raspberry Pi 4, please skip this process, as older models don't have onboard EEPROM.

* Obtain a copy of latest Raspberry EEPROM firmware.
* Format a SD card as FAT32 filesystem.
* Extract its contents to the root of SD card.
* Make sure all files exists in the filesystem root, then plug it into your Pi and turn it on.
  * You may see the upgrade process if you attach a display.
  * Wait it for restarting, if you see a completely green screen then your upgrade is successful.
  * If no screen is attached, after a successful upgrade, the green Activity LED will flash rapidly.
  
#### Partitioning the media
Now you can prepare your SD card for installation.
* For Raspberry Pi 4:
  * GPT partition table, Network Boot and USB Boot are supported out of box after upgrading your EEPROM.
  * Despite GPT is supported, the onboard EEPROM is not UEFI compatible.
  * You can see Pi's booting diagnostic screen (and its attempt to boot infinitely) if there's no media plugged in.
* For Raspberry Pi 3:
  * You can program a permanent bit in your SOC to gain USB and network boot support, but the support is very limited and it does not support GPT partition table.
 
##### Partitioning
Plug your installation media into your PC and begin your installation. You need at least two partitions in your media:

* The first one is a FAT32 partition, and should be at least 100 MB. This partition will store Raspberry Pi's pre-boot configuration (config.txt), kernel command line (cmdline.txt), its kernel (kernel8.img for arm64), device tree files and overlays), and optionally the initial ramdisk (yes, it does support initramfs).

* The second is root filesystem. You can format it as whatever you like, e.g. LVM, btrfs, just if your kernel or initramfs supports it. In most cases, I prefer to choose ext4.

Note: initramfs is required if you install your OS in a Logical Volume or an encrypted filesystem, and it must be copied to the boot partition.

* Optionally you can create a swap partition. The size is uncertain as suspend is not supported under plain Raspberry Pi firmware.
 
Assuming your media presents as /dev/sda, we will use fdisk to partition the media.

THIS WILL OVERWRITE YOUR DISK PARTITION TABLE. If you are uncertain about which device is, execute ```lsblk``` command may help you identify your media.

#### For Raspberry Pi 4 and above

We will be using GPT partition table for a fresh re-partitioning of Raspberry Pi 4. Here we will set two partitions, boot, root. For swap, you can optionally create a dedicate swap partition or use a swap file in your root filesystem.

* Run fdisk as a root
```
# fdisk /dev/sda1
```
* fdisk will present you a prompt:
* Execute command ```g``` to create an empty GPT partition table:
* Execute ```n``` command to create the first partition.


* Create a vfat filesystem using mkfs.vfat for boot partition:
```
# mkfs.vfat -n "BOOT" /dev/sda1
```

Reference:
* https://wiki.aosc.io/aosc-os/installation/manual/arm-raspberry-pi/

* If you have swap partition created, use mkswap to create a swap partiton:
```
# mkswap /dev/sdaX
```

