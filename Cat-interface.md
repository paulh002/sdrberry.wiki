Sdrberry supports the FT891 CAT commands.
CAT commands can be received via USB (serial) and TCP/IP on port 5000
CAT configuration can be set in sdrberry_config.cfg

```
[CAT]
USB = "/dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0"
rate = 921600
port = 5000
```
Supported CAT commands:
FA               // VFO-A current frequency<br>
FB               // VFO-B current frequency<br>
IS_VALUE         // IF Shift amount<br>
IS_STAT          // IF shift off<br>
ID 		 // ID for an FT-891<br>
AI		 // Auto Information off<br>		
MDA		 // Mode for VFO-A (USB)<br>
MDB		 // Mode for VFO-B (USB)<br>
NA		 // Narrow filter mode on or off<br>
RM		 // Meter reading<br>
SH_STAT	         // Adjustable filter width on<br>
SH_VALUE         // Adjustable filter width value = 2,500<br>
SM		 // S-meter reading<br>
ST		 // Split mode off<br>
TX		 // Transmitter off<br>
BND		 // Selected Band<br>
AG		 // AF Gain<br>
FT		 // Step frequency<br>
RG		 // RF Gain<br>
IG		 // Set IG IF Gain<br>
PS		 // Power<br>
RT		 // RIT on/off<br>
RD		 // RIT delta frequency<br>
KS		 // Words per minute<br>
PC		 // Power control<br>