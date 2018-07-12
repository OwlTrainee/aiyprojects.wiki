# Reference
* https://console.cloud.google.com
* https://aiyprojects.withgoogle.com/voice-v1/
* https://github.com/google/aiyprojects-raspbian
  git clone https://github.com/google/aiyprojects-raspbian.git AIY-projects-python
* https://github.com/google/aiyprojects-raspbian/blob/aiyprojects/HACKING.md  

# useful commands
## general
* raspy-config -- enable VNC, wifi and else
## audio related
* alsamixer

# Installation 
## Power 
5V 2.1 Amps of power via micro-USB B connector

## OS Image
TBD 

## enable the audio card
Add the two lines into /boot/config for enabling the voicehat audio card
```
dtoverlay=i2s-mmap
dtoverlay=googlevoicehat-soundcard
```

# Current Progress
* check_audio.py OK
* voice recognizer OK

# Next Steps 
* cloud
* Maybe a small game for kids that can repeat what you say... 


