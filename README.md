# MediaTek MT7902 Driver

> [!TIP]
> Ubuntu 24.04 or Linux Mint with kernel 6.8 (6.8.0-149 or newer)? This fork has a driver that works there: https://github.com/Helias/mt7902/tree/fix-ubuntu-6.8
>
> Kernel 7.1 and newer support the MT7902 without an extra driver.

This is a work in progress MT7902 driver for Linux. Currently, the driver is able to complete the WPA2 handshake but fails to get an IP. 
Falling back to software decryption, it sometimes is able to briefly connect to the internet, but ideally we want to get the firmware decryption working.

Any datasheets or more information about the firmware is probably needed to continue. Any help would be greatly appreciated.

## How do I install?

The driver will try ot be updated with the latest mainline kernel. Currently, that is 6.16rc6.

#### Install linux headers

```sudo apt install linux-headers-`uname -r` ```

#### Download firmware
Download MT7902 firmware from Acer website: https://global-download.acer.com/GDFiles/Driver/Wireless%20LAN/Wireless%20LAN_MTK_3.3.0.633_W11x64_A.zip?acerid=638041027988808845&Step1=&Step2=&Step3=ASPIRE%20A314-23P&OS=ALL&LC=en&BC=ACER&SC=PA_6 

and move `WIFI_MT7902_patch_mcu_1_1_hdr.bin` and `WIFI_RAM_CODE_MT7902_1.bin` to `/lib/firmware/mediatek`

#### Build and load modules: 
This script unloads the modules, calls make, then loads the modules in order of dependency. 

`sudo sh load.sh`

If everything succeeded, you should see the module running:

`lsmod | grep mt7902e`

Check kernel logs:

`sudo dmesg`

## Todo List
- [x] Copy mt7921 to use as mt7902 baseline
- [x] Fix failed to get patch semaphore
- [x] Fix failed to start WM firmware
- [x] Use EXT commands for dev_info_update, bss_info_update, sta_rec_update
- [x] WPA handshake
- [ ] Firmware decryption
- [ ] Connect to wifi (stable)

Lower priority:
- [ ] Fix power saving mode / suspend
- [ ] IPv6
- [x] Rename all functions from mt7921 to mt7902
- [ ] Clean up code
