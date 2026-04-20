# Suppress password for sudo command

The following steps will allow the pi user to use sudo without asking for a password.
```
echo "pi ALL=(ALL) NOPASSWD: ALL" >> 010_pi-nopasswd
sudo cp  010_pi-nopasswd /etc/sudoers.d/.
sudo chmod 0440 /etc/sudoers.d/010_pi-nopasswd
```

You can also execute the script in the install directory
```
chmod +x ./sdrberry/install/no_sudo_passwd.sh
./sdrberry/install/no_sudo_passwd.sh
```
