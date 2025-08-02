In the setup page is an option to shutdown sdrberry.
The disk will be flushed and the pi will reboot.
Powerdown is a manual activity.

To allow the user pi to issue a reboot sdrberry need to have the capability to do so.
The capability can be granted with following command:

```
sudo setcap cap_sys_boot+ep /usr/local/bin/sdrberry
```