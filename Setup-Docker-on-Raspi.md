Note (2018-09-19): Even though it should still work, this is a little outdated. Hypriot now provides a tool called "flash" which obsoletes most of the steps.

1. on the Mac (replace XYZ wit the disk number)
  - [Download Hypriot](https://blog.hypriot.com/downloads/) image: https://blog.hypriot.com/downloads/
  - `unzip`
  - insert an empty SD card into your Mac
  - `diskutil list`
  - `diskutil unmountdisk /dev/diskXYZ`
  - `sudo dd if=~/Downloads/hypriotos-rpi-v1.4.0.img of=/dev/diskXYZ bs=1m`
  - `diskutil unmountdisk /dev/diskXYZ`

2. insert Hypriot SD card into RaspberryPi, connect to network, then power

3. on the Mac
  - find zPi3 IP address
    - grab your IP (e.g. ipconfig getifaddr en0)
    - `nmap -sP THE-IP-ADDRESS/24 | grep black-pearl`
      - or on macOS: `ping black-pearl.local`
  - `ssh-copy-id pirate@zpi3` (default password is `hypriot`)
  - `ssh pirate@THE-IP-ADDRESS`
    - `docker info`
    - `change password`

4. Next you may want to setup your Mac to [remote control the Raspi Docker](Remote-Control-Raspi-Docker)