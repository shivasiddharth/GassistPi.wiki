### CLONE THE PROJECT  
**Open the terminal and execute the following:**  
`git clone https://github.com/shivasiddharth/GassistPi`
***
### INSTALL AUDIO CONFIG FILES  
1. **Update OS and Kernel using:**      
`sudo apt-get update`  
`sudo apt-get install raspberrypi-kernel`
  
1. **Restart Pi**  

> The speaker-test command is used to initialize alsa, so please do not skip that.  
> AIY-HAT and CUSTOM-HAT users, please reboot the Pi at places mentioned, else it will lead to audio and taskbar issues.  

3. **Choose the audio configuration according to your setup.**   
 3.1. **USB DAC or USB Sound CARD users:**   
`sudo chmod +x /home/pi/GassistPi/audio-drivers/USB-DAC/scripts/install-usb-dac.sh`  
`sudo /home/pi/GassistPi/audio-drivers/USB-DAC/scripts/install-usb-dac.sh`  
`speaker-test`  
 3.2. **AIY-HAT users:**  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/configure-driver.sh`  
`sudo /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/configure-driver.sh`  
`sudo reboot`  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/install-alsa-config.sh`  
`sudo /home/pi/GassistPi/audio-drivers/AIY-HAT/scripts/install-alsa-config.sh`  
`speaker-test`  
 3.3. **USB MIC AND HDMI users:**    
`sudo chmod +x /home/pi/GassistPi/audio-drivers/USB-MIC-HDMI/scripts/install-usb-mic-hdmi.sh`  
`sudo /home/pi/GassistPi/audio-drivers/USB-MIC-HDMI/scripts/install-usb-mic-hdmi.sh`  
`speaker-test`  
 3.4. **USB MIC AND AUDIO JACK users:**  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/USB-MIC-JACK/scripts/usb-mic-onboard-jack.sh`  
`sudo /home/pi/GassistPi/audio-drivers/USB-MIC-JACK/scripts/usb-mic-onboard-jack.sh`  
`speaker-test`   
3.5. **CUSTOM VOICE HAT users:**  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/install-i2s.sh`  
`sudo /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/install-i2s.sh`  
`sudo reboot`  
`sudo chmod +x /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/custom-voice-hat.sh`  
`sudo /home/pi/GassistPi/audio-drivers/CUSTOM-VOICE-HAT/scripts/custom-voice-hat.sh`    
`speaker-test`    

1. **Those Using HDMI/Onboard Jack, make sure to force the audio. In terminal, run:**  
`sudo raspi-config`    
**In the window, select advanced options, then audio and choose to force audio.**  

> Those using any other DACs or HATs install the cards as per the manufacturer's guide and then you can try using the USB-DAC config file after changing the hardware ids.    

5. **Restart Pi**  

6. **Check the speaker using the following command:**  
`speaker-test -t wav`    

***

[<<<<<<[Previous Page]](https://github.com/shivasiddharth/GassistPi/wiki/Getting-started)     [[Next Page]>>>>>>](https://github.com/shivasiddharth/GassistPi/wiki/Setting-up-Google-Assistant-as-a-Headless-Unit-to-Auto-start-on-Boot)