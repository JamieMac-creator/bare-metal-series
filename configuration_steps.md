To set up the forwarding of the USB through to WSL, follow the instructions on https://learn.microsoft.com/en-us/windows/wsl/connect-usb

Packages that need to be installed for this to work are:

- gcc-arm-none-eabi
- stlink-tools
- usbutils (this is so we can run lsusb to confirm the stlink attached)
- gdb-multiarch (suggested by copilot to fix program crashing errors)

Note that VSCode expects the gdb-multiarch to be called arm-none-eabi-gdb, and for it to be next to the similarly prefixed -nm and -objdump binaries. The simplest way to do this seems to be to symlink the gdb-multiarch binary to this path:

sudo ln -s /usr/bin/gdb-multiarch /usr/bin/arm-none-eabi-gdb