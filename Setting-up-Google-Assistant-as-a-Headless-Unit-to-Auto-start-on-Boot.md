1. **Make the service installer executable using:**  
`sudo chmod +x /home/pi/GassistPi/scripts/service-installer.sh`   

1. **Run the service installer using:**   
`sudo /home/pi/GassistPi/scripts/service-installer.sh`      

> Pi3 and Armv7 users, if you need custom wakeword functionality, then enable both the services, else enable just the "gassistpi-ok-ggogle.service" - Pi Zero, Pi A and Pi 1 B+ users, enable snowboy services alone. 

3. **Enable the services using:**   
`sudo systemctl enable gassistpi-ok-google.service`  
`sudo systemctl enable snowboy.service`  
**To stop music playback using a pushbutton connected to GPIO 23 enable stopbutton.service**  
`sudo systemctl enable stopbutton.service`  
  
> Pi3 and Armv7 users, if you need custom wakeword functionality, then start both the services, else start just the "gassistpi-ok-ggogle.service" - Pi Zero, Pi A and Pi 1 B+ users, start snowboy.service alone.    

4. **Start the services using:**  
`sudo systemctl start gassistpi-ok-google.service`  
`sudo systemctl start snowboy.service`  
**To stop music playback using a pushbutton connected to GPIO 23 start stopbutton.service**  
`sudo systemctl start stopbutton.service`    

5. **RESTART and ENJOY**  


***
[<<<<<<[Previous Page]](https://github.com/shivasiddharth/GassistPi/wiki/Installing-Google-Assistant)     [[Next Page]>>>>>>](https://github.com/shivasiddharth/GassistPi/wiki/Customizations)