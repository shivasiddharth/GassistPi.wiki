
1. **Create a credentials file**  
Refer to this [doc](https://developers.google.com/assistant/sdk/develop/python/config-dev-project-and-account) for creating the credentials file.
  
1. **Download credentials (.json) file**  

1. **Place the .json file in/home/pi directory**   

1. **Rename it to assistant, that is, assistant.json**  

> Use the one-line installer for installing Google Assistant and Snowboy dependencies  
> Pi3 and Armv7 users use the "gassist-installer-pi3.sh" installer and Pi Zero, Pi A and Pi 1 B+ users use the "gassist-installer-pi-zero.sh" installer. Snowboy installer is common for both  

5. **Make the installers Executable using:**  
`sudo chmod +x /home/pi/GassistPi/scripts/gassist-installer-pi3.sh`  
`sudo chmod +x /home/pi/GassistPi/scripts/gassist-installer-pi-zero.sh`  
`sudo chmod +x /home/pi/GassistPi/scripts/snowboy-deps-installer.sh`  

> Pi3 and Armv7 users use the "gassist-installer-pi3.sh" installer and Pi Zero, Pi A and Pi 1 B+ users use the "gassist-installer-pi-zero.sh" installer. Snowboy installer is common for both
> Don't be in a hurry and Don't run them parallely, Run them one after the other  

6. **Execute the installers using:**  
`sudo  /home/pi/GassistPi/scripts/snowboy-deps-installer.sh`  
`sudo  /home/pi/GassistPi/scripts/gassist-installer-pi3.sh  `  
`sudo  /home/pi/GassistPi/scripts/gassist-installer-pi-zero.sh`  

7. **Copy the google assistant authentication link from terminal and authorize using your google account.**  

8. **Copy the authorization code from browser onto the terminal and press enter.**  

9. **Move into the environment and test the google assistant according to your board**  
`source env/bin/activate `   
**Pi 2B and Pi 3B users, run the following:**   
`google-assistant-demo`  
**Pi Zero, Pi A and Pi 1 B+ users, run the following:**  
`googlesamples-assistant-pushtotalk `  

**After verifying the working of assistant, close and exit the terminal**  


***
[<<<<<<[Previous Page]](https://github.com/shivasiddharth/GassistPi/wiki/Preparing-for-Google-Assistant-Installation)     [[Next Page]>>>>>>](https://github.com/shivasiddharth/GassistPi/wiki/Setting-up-Google-Assistant-as-a-Headless-Unit-to-Auto-start-on-Boot)