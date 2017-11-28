## Setup SD Card

```
sudo parted -s /dev/sdc1 \
mklabel msdos \
mkpart primary fat32 1M 30M \
mkpart primary ext4 30M 100%

sudo mkfs.vfat /dev/sdx1
sudo mkfs.ext4 /dev/sdx2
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

Next we'll copy over the new `u-boot.bin` over to `/mnt/sdc1/`
```
cd ~/git/poky/build/tmp/deploy/images/raspberrypi3-64/u-boot.bin /mnt/sdc1/kernel8.img
```

Next we'll extract the new filesystem to `/mnt/sdc2/`
```
sudo tar -xvf rpi-basic-image-raspberrypi3-64.tar.bz2 -C /mnt/sdc2 
```
