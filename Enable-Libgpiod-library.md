## Enable libgpiod library:

1. Go to Buildroot directory.
2. Type make menuconfig on the terminal from the current directory.
3. Select Target Packages -> Select Libraries -> Select Hardware Handling -> Select [*] libgpiod.
4. Once the above step is done a new submenu appears below libgpiod. Select [*] install tools.
5. Save the changes and exit the menuconfig.

## Verifying libgpiod in the target system:

1. After enabling the libgpiod library, create a bootable image by running ./build.sh in the parent directory.
2. Once the bootable image is obtained and loaded into the Raspberry Pi, type cd /usr/lib in the terminal. 
3. Type ls in the same directory and verify libgpiod is installed into the target system.