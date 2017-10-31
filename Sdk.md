# Create generate SDK
Time to generate an SDK specific to our raspberry pi hardware. The SDK will allow you to compile software against the specific hardware.

The SDK needs to be genereated specific to the host machines architecture, configure `local.conf` to specifiy the `SDKMACHINE`

For 32-bit machines:
```
SDKMACHINE? = "i686"
```

For 64-bit machines:
```
SDKMACHINE? = "X64_86"
```

Populate SDK
```
bitbake rpi-basic-image -c populate_sdk
```

Once the SDK has been generated, we can install it.
```
cd tmp/deploy/sdk
./poky-glibc-i686-rpi-basic-image-i586-toolchain-2.2.2.sh
```

## Validate newly generated SDK
You'll need to source the file anytime you start a new terminal session.
```
source /opt/poky/2.2.2/environment-setup-i586-poky-linux
```

Create `hello_world.c` in your home directory.
```
touch ~/hello_world.c
```

let's just have it print out hello world...place the following in `hello_world.c`
```
#include <stdio.h>

int main(int argc, char** argv)
{
    printf("hello world!\n");
    return 0;
}
```

Make sure you're in your home directory if you aren't already there.
```
cd ~
${CC} hello_world.c
```

If everything is good, you'll see an output file called `a.out`...which is what we expect to see.