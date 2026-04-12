Sdrberry installs the gpio driver for the pi5. This driver is not supported by PA3GSB any more but runs on the default linux kernel of Raspberry pi OS.
To use the PIO driver you have to patch the linux kernel of Raspberry pi OS.
This can be done by running patch_os.sh script on the Raspberry pi. The patching of the OS will take some time. Best to use a high speed USB drive for this action.
After the OS is patched you can install the PIO driver with install_pi.sh.
```
cd ~
cp ./sdrberry/install/patch_os.sh .
chmod +x patch_os.sh
./patch_os.sh
```
After patching reboot the pi.
To install the pio driver.
```
cd ~
cp ./sdrberry/install/install_pio.sh .
chmod +x install_pio.sh
./install_pio.sh
```
 