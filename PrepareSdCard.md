## Setup SD Card

```
sudo parted -s /dev/sdc1
mklabel msdos
mkpart primary fat32 1M 30M
mkpart primary ext4 30M 100%
```

## Mount new partitions
```
sudo mkdir /mnt/sdc1
sudo mkdir /mnt/sdc2

sudo mount /dev/sdc1 /mnt/sdc1
sudo mount /dev/sdc2 /mnt/sdc2
```
The commands above assumes the SD card is `/dev/sdc1`, you can confirm your device by checking `dmesg` once your card is plugged in.

## Required Bootloader files
There are a few required files for booting the raspberry pi.

```
cd ~
git clone git@github.com:raspberrypi/firmware.git
cd firmware
cp boot/{bootcode.bin,fixup.dat,start.elf} /mnt/sdc1
sync
```