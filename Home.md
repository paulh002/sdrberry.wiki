## Intro
Sdrberry is a hobby project that as with all Raspberry pi projects need some linux / pi experience to proper function.
In this wiki I want to list several tips in solving common problems.

## Versions
### Wayland
The latest version of Sdrberry is based on linux wayland. Device management like screen, mouse and keyboard is executed by wayland and not any more by Sdrberry. This reduces complexities and makes it possible to run other, wayland, software at the same time.

### Framebuffer
Currently there are two versions of sdrberry. One version is based on linux framebuffer. sdrberry (LVGL) writes directly to the screen framebuffer. This only works when the raspberry operating system is switched to CLI mode. So no graphical user interface.
The downside of this approach is the support for displays and input devices. This has to be managed by sdrberry and is more limited

## Tips
The most easy approach is to install sdrberry on a clean raspberry pi 64 bits Operating system.
I use myself a high quality USB stick from samsung, like the FIT Plus 64 GB. These are very reliable compared to SD cards which will fail most of the times.
The screen size is optimised for displays of 800x480 with colordepth of 16 colors or 1280 x 720 32 bit colors for Pi Touch2. This can be changed in the configuration file depending on the display used.
Sdrberry need an audio adapter with microphone to operate, most easy is an USB Audio adapter. Most cheap audio adapters work fine. Myself I use a UGREEN USB audio adapter. 
If you put your raspberry pi with sdr tranceiver in a metal box, it is wise to use an audio transformer to isolate the microphone input. 

Sdrberry uses SoapySDR to connect to the SDR tranceiver you use. If you are using multiple SDR software packages like pihpsdr make sure it also uses SoapySDR or check before using Sdrberry that SoapySDR can use the SDR device. (See page for Radioberry)

 