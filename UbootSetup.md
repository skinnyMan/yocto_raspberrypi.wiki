# Configure U-boot

Since we'll be booting via TFTP, we'll need to configure an IP Address for both the host and the TFTP Server.
```
setenv ipaddr <desired_ip_address>
setenv serverip <tftp_server_ip>
saveenv
```
In my case my Raspberry Pi will use `192.168.20.100` and my TFTP server will be at `192.168.20.31`

```
setenv ipaddr 192.168.20.100
setenv serverip 192.168.20.31
saveenv
```


Configure the arguments that will get passed into the kernel.
```
setenv bootargs "8250.nr_uarts=1 console=ttyS0,115200 console=tty1 root=/dev/mmcblk0p2 rootwait"
saveenv
```


Configure the boot command.
The kernel image produced by Yocto will be named `Image`, and the device tree blob file will be called `Image-bcm2710-rpi-3-b.dtb`. Both files exist in my TFTP servers directory `/tftpboot/`.
```
setenv bootcmd "tftp ${kernel_addr_r} Image; tftp ${ftd_addr_r} Image-bcm2710-rpi-3-b.dtb; booti ${kernel_addr_R} -${fdt_addr_r}"
saveenv
```