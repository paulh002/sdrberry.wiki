The screen resolution can be set in the cfg file (sdrberry_config.cfg)

Default 800x480 DSI display:
```
[screen]
resolution = "0"
```

Possible resolutions are
```
0 800x480 (default)
1 800x600
2 1024x768
3 1280x720
4 1600x1200
5 1920x1080
6 2048x1080
7 2560x1440
8 3200x1800
9 3840x2160
```

For Raspberry pi Touch 2 display the screen resolution has to be set to 1280x720 but the screen has to be rotated.
Also the touch interface need to be rotated, but this is done already by the graphic software. In sdrberry_config.cfg set following options:
```
[input]
touch_swap_xy = "0"

[screen]
resolution = "3"
rotation = "1"
``` 