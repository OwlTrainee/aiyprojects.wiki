# Reference
* https://console.cloud.google.com
* https://aiyprojects.withgoogle.com/voice-v1/
* https://github.com/google/aiyprojects-raspbian
  git clone https://github.com/google/aiyprojects-raspbian.git AIY-projects-python

# useful commands
## general
* raspy-config -- enable VNC, wifi and else
## audio related
* alsamixer

# Installation 
## Power 
5V 2.1 Amps of power via micro-USB B connector

## enable the audio card
* add the two lines into /boot/config for enabling the voicehat audio card
```
dtoverlay=i2s-mmap
dtoverlay=googlevoicehat-soundcard
```

