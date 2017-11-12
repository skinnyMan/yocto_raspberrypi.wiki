# Setup Yocto

## Setup Environment

1. Install required software
```
sudo apt-get install -y chrpath gawk texinfo git
```
We'll place our git directory in our home directory, this guide assumes all repos will be placed here.

```
cd ~
mkdir git
cd git
```



## Get the source code...

1. Clone the yocto git repo, we'll be using version 2.2 also known as Morty.

checkout this [link](https://wiki.yoctoproject.org/wiki/Releases) for the latest versions.
```
cd ~/git
git clone git://git.yoctoproject.org/poky
cd poky
git checkout tags/yocto-2.2.2 -b morty_2.2.2
```

2. Since the project is specific to the raspberry pi, we'll be needing meta-raspberrypi which can be found [here](http://git.yoctoproject.org/cgit.cgi/meta-raspberrypi/)
```
git clone  http://git.yoctoproject.org/cgit.cgi/meta-raspberrypi/
cd meta-raspberrypi
git checkout morty
```

3. There is also a dependency on meta-python which is part of openembedded.
```
git clone git@github.com:openembedded/meta-openembedded.git
cd meta-openembedded
git checkout morty
```
Note the checkout of the morty branch, allowing the meta-raspberrypi version to match the yocto version.

The poky directory should now include the meta-raspberrypi directory, see image below.

![](images/2017-10-27-16-40-26.png)

## Configure Yocto

1. Add the meta-raspberrypi to BBLAYERS.
```
cd ~/git/poky
source oe-init-build-env
vim conf/bblayers.conf
```

Add the following line to the bblayers.conf: `/home/<username>/git/poky/meta-raspberrypi \`, see image below.
```
BBLAYERS ?= " \
  /home/adiaz004/git/poky/meta \
  /home/adiaz004/git/poky/meta-poky \
  /home/adiaz004/git/poky/meta-yocto-bsp \
  /home/adiaz004/git/poky/meta-raspberrypi \
  /home/adiaz004/git/poky/meta-openembedded/meta-python \
  /home/adiaz004/git/poky/meta-openembedded/meta-oe \

  "

```

2. Next, we need to setup Yocto to build a 64-bit image for the raspberry pi.

Edit the `conf/local.conf` file

```
vim  conf/local.conf
```

Modify the `MACHINE` tagrget to `raspberrypi3-64`

```
MACHINE ??= "raspberrypi3-64"
GPU_MEM = "16"
IMAGE_INSTALL_append = " connman connman-client "
```
and add the following lines to the end of the file.
```
BB_NUMBER_THREADS ?= "${@bb.utils.cpu_count()}"
PARALLEL_MAKE ?= "-j ${@bb.utils.cpu_count()}"

```
The first line tells Yocto to build a 64 bit image for the raspberry pi 3.
The second line defines the GPU memory in MegaBytes.
The third line will include the command line network manager in the image.

3. Build the images

First we'll create the U-Boot bootloader
```
bitbake uboot
```

Next we'll create the actual linux distro

```
bitbake rpi-basic-image
```

This step may take a few hours....go enjoy a coke and a smile. 

4. Verify build

Once the build process is complete, you should have a directory that looks something like this...
```
adiaz004@ubuntu1204:~/git/poky/build$ ls tmp/deploy/images/raspberrypi3-64/
bcm2835-bootfiles                                                        Image-hifiberry-dacplus.dtbo
Image                                                                    Image-hifiberry-digi.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-bcm2710-rpi-3-b-20171015184236.dtb     Image-i2c-rtc.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-bcm2837-rpi-3-b-20171015184236.dtb     Image-iqaudio-dac.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-hifiberry-amp-20171015184236.dtbo      Image-iqaudio-dacplus.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-hifiberry-dac-20171015184236.dtbo      Image-lirc-rpi.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-hifiberry-dacplus-20171015184236.dtbo  Image-pi3-disable-bt.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-hifiberry-digi-20171015184236.dtbo     Image-pi3-miniuart-bt.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-i2c-rtc-20171015184236.dtbo            Image-pitft22.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-iqaudio-dac-20171015184236.dtbo        Image-pitft28-resistive.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-iqaudio-dacplus-20171015184236.dtbo    Image-pps-gpio.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-lirc-rpi-20171015184236.dtbo           Image-raspberrypi3-64.bin
Image-1-4.9.27+git0+9a5f215eda-r0-pi3-disable-bt-20171015184236.dtbo     Image-rpi-ft5406.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-pi3-miniuart-bt-20171015184236.dtbo    Image-vc4-kms-v3d.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-pitft22-20171015184236.dtbo            Image-w1-gpio.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-pitft28-resistive-20171015184236.dtbo  Image-w1-gpio-pullup.dtbo
Image-1-4.9.27+git0+9a5f215eda-r0-pps-gpio-20171015184236.dtbo           modules-1-4.9.27+git0+9a5f215eda-r0-raspberrypi3-64-20171015184236.tgz
Image-1-4.9.27+git0+9a5f215eda-r0-raspberrypi3-64-20171015184236.bin     modules-raspberrypi3-64.tgz
Image-1-4.9.27+git0+9a5f215eda-r0-rpi-ft5406-20171015184236.dtbo         rpi-basic-image-raspberrypi3-64-20171015230205.rootfs.ext3
Image-1-4.9.27+git0+9a5f215eda-r0-vc4-kms-v3d-20171015184236.dtbo        rpi-basic-image-raspberrypi3-64-20171015230205.rootfs.manifest
Image-1-4.9.27+git0+9a5f215eda-r0-w1-gpio-20171015184236.dtbo            rpi-basic-image-raspberrypi3-64-20171015230205.rootfs.rpi-sdimg
Image-1-4.9.27+git0+9a5f215eda-r0-w1-gpio-pullup-20171015184236.dtbo     rpi-basic-image-raspberrypi3-64-20171015230205.rootfs.tar.bz2
Image-bcm2710-rpi-3-b.dtb                                                rpi-basic-image-raspberrypi3-64.ext3
Image-bcm2837-rpi-3-b.dtb                                                rpi-basic-image-raspberrypi3-64.manifest
Image-hifiberry-amp.dtbo                                                 rpi-basic-image-raspberrypi3-64.rpi-sdimg
Image-hifiberry-dac.dtbo                                                 rpi-basic-image-raspberrypi3-64.tar.bz2
```

5. Copy Images and device tree down to `/tftpboot`
```
cp tmp/deployimages/raspberrypi3-64/Image /tftpboot/
cp tmp/deployimages/raspberrypi3-64/Image-bcm2710-rpi-3-b.dtb /tftpboot/
```

Jump to [SD Card Setup](wiki/PrepareSdCard) to get the raspberry pi booting with our new image.