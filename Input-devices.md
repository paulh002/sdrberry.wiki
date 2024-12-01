Sdrberry supports several input devices:
* Mouse
* Keyboard
* Contour ShuttleXress
* USB CAT interface (Like ESP32)
* USB Volume controler (cheap Aliexpress volume controler)

Midi is not tested yet. The driver is already present but need some extra development and testing.

Sdrberry has implemented a CAT interface based on the FT-891 CAT set but is extended. Sdrberry will check the USB bus if there is a CAT device, 
this is configured in sdrberry_config.cfg. 
```
[CAT]
USB = "/dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0"
```
