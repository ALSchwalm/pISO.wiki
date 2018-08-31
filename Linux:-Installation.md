After you have downloaded and extracted the 'sdcard.img' file, follow the steps below to set up the SD card:

1. Open a terminal application such as `xterm` or `gnome-terminal`
2. Plug in your SD card to you computer and note what device appears in '/dev' (NOTE: you can find this easily by looking at the output of `dmesg`). This will probably be something like '/dev/mmcblk0'.
3. Format the SD card by writing zeros to the card: `dd if=/dev/zero of=/dev/<your device here> bs=1MB`, where '\<your device here\>' is the name from step 2.
4. Write the OS image to the SD card: `dd if=sdcard.img of=/dev/<your device here> bs=1MB`, where '\<your device here\>' is the name from step 2.
5. Remove the SD card from your computer.