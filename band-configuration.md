In sdrberry_settings.cfg are the ham bands preconfigured. The bands follow the Dutch bandplans, but can be easily changed.
In the section [band] of sdrberry_settings.cfg are the high and low extremes of each band configured.
The entries labels and meters is used to display the band in the band pane in the GUI.
Each band can be displayed in meters, centimeters, or milimeters if you like. This can be configured in the Band page when you scroll down.
When you edit the cfg file directly it is important that each row (f_high, f_low, ..) have the same amount of entries.
The mode entry is used to switch the mode of the receiver when switching between bands.

![image](https://github.com/user-attachments/assets/66ebcabe-db25-47f9-b589-b995cf27f5d1)

```
[bands]
f_high = {"3800000", "5450000", "7200000", "10350000", "14350000", "18168000", "21450000", "29000000", "52000000", "70500000", "107000000", "146000000", "436000000", "1300000000", "2400000000"}
f_low = {"3500000", "5350000", "7000000", "10000000", "14000000", "18068000", "21000000", "28000000", "50000000", "70000000", "83000000", "144000000", "430000000", "1240000000", "2320000000"}
labels = {"m", "m", "m", "m", "m", "m", "m", "m", "m", "m", "m", "m", "cm", "cm", "cm"}
meters = {"80", "60", "40", "30", "20", "17", "15", "10", "6", "4", "3", "2", "70", "23", "13"}
mode = {"lsb", "lsb", "lsb", "lsb", "usb", "usb", "usb", "usb", "usb", "usb", "usb", "usb", "usb", "usb", "usb"}
```

In the i2c section it is possible to configure the i2c commands to switch a bandfilter.
The i2c entries can be configured in the settings tab page in the GUI.