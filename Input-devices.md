Sdrberry supports several input devices:
* touch
* Mouse
* Keyboard
* Contour ShuttleXress
* USB CAT interface (Like ESP32)
* USB Volume controler (cheap Aliexpress volume controler)

Standard touch screens are detected by sdrberry. However nonstandard driver can not always be found. To help sdrberry to find the correct driver
You can add the driver name to the cfg file. Change the touchscreen entry to the correct driver name.
Touch xy coordinates can be swapped by setting touch_swap_xy to 0,1,2 or 3

```
0 no swap
1 xy swap
2 x inverted
3 rotate
```

```
[input]
mouse = "Mouse"
touch_swap_xy = "0"
touchscreen = "raspberrypi-ts"
```


Midi is not tested yet. The driver is already present but need some extra development and testing.

Sdrberry has implemented a CAT interface based on the FT-891 CAT set but is extended. Sdrberry will check the USB bus if there is a CAT device, 
this is configured in sdrberry_config.cfg. 
```
[CAT]
USB = "/dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0"
```
The following CAT commands are supported:
```
AB   // Copy VFO-A to VFO-B
AI   // ( 0 or 1) Turn auto-information on or off
BA   // Copy VFO-B to VFO-A
BS   // Band select
EX   // Menu commands (ignored)
FA   // Set or request VFO-A frequency
FB   // Set or request VFO-B frequency
ID   // Request radio's ID (0650 for the FT-891)
IF   // Information request/answer
IS0  // Set or request IF shift
MD0 // Set or request mode (USB, LSB, CW, etc.)
NA0  // Request narrow IF shift
OI   // Opposite Band Information request/answer
RIC  // Alternate way of asking for split status
RM   // Read meter
SH0 // Set or request IF bandwidth
SM0  // Read S-meter
ST   // ( 0 - 2) Split mode off, on or on +5KHz up
SV   // Swap VFOs
TX   // Set or request transmit/receive status
FT   // Frequency Tune step frequency + or - X  (It is assumed tranceiver will respond with FA or FB command
AG   // Set Volume
RG   // Set rf gain
GT   // Get command 0 = Max Volume, 1 Max Gain, 2 List bands, 3 List Filter
IG
```

