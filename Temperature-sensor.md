Sdrberry can display the temperature of an one wire temperature sensor DS18B20.
These sensors are supported by the raspberry pi and connected to ground, 3.3v and GPIO 4.
When this GPIO is in use by an other device like the radioberry then you can reassign it to different GPIO.
For example, in this case GPIO 14 is used for this you have to switch off the uart.

```
[all]
dtoverlay=radioberry
enable_uart=0
dtoverlay=w1-gpio,gpiopin=14
```
Temperature of internal PA for the sdrberry with the radioberry SDR
<img width="801" height="477" alt="image" src="https://github.com/user-attachments/assets/ef94e2a2-5b8a-45e4-85b7-5e3592bc75ad" />

