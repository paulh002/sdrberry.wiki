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
| Command  | Description |
|----------|-------------|
| FA       | VFO-A current frequency |
| FB       | VFO-B current frequency |
| IS_VALUE | IF Shift amount |
| IS_STAT  | IF shift off |
| ID       | ID for an FT-891 |
| AI       | Auto Information off |
| MDA      | Mode for VFO-A (USB) |
| MDB      | Mode for VFO-B (USB) |
| NA       | Narrow filter mode on or off |
| RM       | Meter reading |
| SH_STAT  | Adjustable filter width on |
| SH_VALUE | Adjustable filter width value = 2,500 |
| SM       | S-meter reading |
| ST       | Split mode off |
| TX       | Transmitter on/off |
| BND      | Selected Band |
| AG       | AF Gain |
| FT       | Step frequency |
| RG       | RF Gain |
| IG       | Set IG IF Gain |
| PS       | Power |
| RT       | RIT on/off |
| RD       | RIT delta frequency |
| KS       | Words per minute |
| PC       | Power control |