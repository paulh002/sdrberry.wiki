## Installation
Download the install file in pi home directory (the install script supports different SDR's) The install script can install DSI or Waveshare 7 inch display SDR Unit being used Supported: hackfr = HRF / HifiBerry = HFB / Pluto = PLT / RadioBerry = RDB / No = No device If you want to install the devices using current packages add Y to the install command install DEVICE LCD PACKAGE Y/N

```
wget https://github.com/paulh002/sdrberry/blob/sdrberry_wayland/install/install.sh
chmod +x install.sh
./install.sh HFB
```

For radioberry use
```
./install.sh RDB
```
## Autostart
To enable auto start create ./.config/labwc/rc.xml autostart.
```
vi ./.config/labwc/rc.xml autostart
sdrberry >> /home/pi/sdrberry.log 2>&1
```
Now sdrberry should start after reboot. 

## Display rotation
To rotate screen add line below to autostart ./.config/labwc/autostart
```
wlr-randr --output DSI-1 --transform 270 &
vi ./.config/labwc/rc.xml autostart
sdrberry >> /home/pi/sdrberry.log 2>&1
```
## Touch screen calibrarion
The DSI touch screen by default covers all displays connected to the raspberry pi.
Because of this the touch screen is not matching with the GUI on the DSI screen.
To limit the touch screen to the DSI display add 

```
sudo vi ./.config/labwc/rc.xml
<labwc_config>
<touch deviceName="Goodix Capacitive TouchScreen" mapToOutput="DSI-1"/>
</labwc_config>
```

## Menu entry
To add Sdrberry to the accessory menu create file below
```
vi ~/.local/share/applications/sdrberry.desktop

[Desktop Entry]
Version=1.0
Type=Application
Name=Sdrberry
Comment=A fullscreen Wayland application with keyboard/mouse input
Exec=sh -c "/usr/local/bin/sdrberry >> /home/pi/sdrberry.log 2>&1"
Icon=utilities-terminal
Terminal=false
Categories=Utility;
StartupNotify=false
NoDisplay=false
MimeType=application/x-executable;
```
Execute following commands to enable menu item
```
sudo chmod +x ~/.local/share/applications/sdrberry.desktop
update-desktop-database ~/.local/share/applications

```