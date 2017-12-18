## Note:
**Prior to 12th Nov 2017, GassistPi was running on Python2 and since then has been upgraded to Python3. Users who installed GassistPi prior to 12th Nov 2017, please reformat the SD Card and re-install the Assistant to update the project to Python3.**

**Unless Google updates/upgrades the core of the Google Assistant it is usually unmodified on each update, and the updates to the project I do, just needs an extra bunch of dependencies for new actions.   
So, existing Python3 GassistPi users, can update the project using the script given in the following [link](https://github.com/shivasiddharth/GassistPi/blob/update-script/GassistPi-01-Dec-2017-update.sh). New users, follow along.**

**CLI or Raspbian Lite does not support all features and Custom wakeword does not work with Google's AIY image. So please use the Standard Raspbian Desktop image- Link https://www.raspberrypi.org/downloads/raspbian/**


***

# Preparing for Google Assistant Installation
***
## CLONE THE PROJECT
**Open the terminal and execute the following:**  
`git clone https://github.com/shivasiddharth/GassistPi`

## INSTALL AUDIO CONFIG FILES
**Update OS and Kernel using:**      
`sudo apt-get update`  
`sudo apt-get install raspberrypi-kernel`
  
**Restart Pi**  

**Choose the audio configuration according to your setup.**   
**The speaker-test command is used to initialize alsa, so please do not skip that.**
**AIY-HAT and CUSTOM-HAT users, please reboot the Pi at places mentioned, else it will lead to audio and taskbar issues.**

**USB DAC or USB Sound CARD users:**   
`sudo chmod +x /home/pi/GassistPi/audio-drivers/USB-DAC/scripts/install-usb-dac.sh`  
`sudo /home/pi/GassistPi/audio-drivers/USB-DAC/scripts/install-usb-dac.sh`  
`speaker-test`  

**AIY-HAT users:**  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/configure-driver.sh`  
`sudo /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/configure-driver.sh`  
`sudo reboot`  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/install-alsa-config.sh`  
`sudo /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/install-alsa-config.sh`  
`speaker-test`  

**USB MIC AND HDMI users:**    
`sudo chmod +x /home/pi/GassistPi/audio-drivers/USB-MIC-HDMI/scripts/install-usb-mic-hdmi.sh`  
`sudo /home/pi/GassistPi/audio-drivers/USB-MIC-HDMI/scripts/install-usb-mic-hdmi.sh`  
`speaker-test`  

**USB MIC AND AUDIO JACK users:**  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/USB-MIC-JACK/scripts/usb-mic-onboard-jack.sh`  
`sudo /home/pi/GassistPi/audio-drivers/USB-MIC-JACK/scripts/usb-mic-onboard-jack.sh`  
`speaker-test`   

**CUSTOM VOICE HAT users:**  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/install-i2s.sh`  
`sudo /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/install-i2s.sh`  
`sudo reboot`  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/custom-voice-hat.sh`  
`sudo /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/custom-voice-hat.sh`    
`speaker-test`    

**Those Using HDMI/Onboard Jack, make sure to force the audio. In terminal, run:**  
`sudo raspi-config`    
**In the window, select advanced options, then audio and choose to force audio.**  

**Those using any other DACs or HATs install the cards as per the manufacturer's guide and then you can try using the USB-DAC config file after changing the hardware ids.**  

**Restart Pi**  

**Check the speaker using the following command:**  

`speaker-test -t wav`    

***
