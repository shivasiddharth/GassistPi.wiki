## Internet Radio Streaming
Radio streaming has been enabled for both OK-Google and Custom hotwords/wakewords.  
Useful links for obtaining radio streaming links:   
http://www.radiosure.com/stations/  
http://www.live-radio.net/worldwide.shtml  
http://worldradiomap.com/map/  

## Music Streaming from YouTube
Music streaming has been enabled for both OK-Google and Custom hotwords/wakewords.  

> Radio streaming and Music Streaming feature are resource hogs considering the limitations of Pi Zero's processing power,  users are advised to not use the Radio streaming and Music Streaming feature

## Voice over control of NodeMCU  
1. Download the Arduino IDE code for Nodemcu from here: https://github.com/shivasiddharth/iotwemos/blob/master/Google-Home-NodeMCU.ino 
1. Add the wifi credentials, make the desired changes and upload the Arduino code onto the NodeMCU and get the IP address from the serial monitor.  
1. Add the NodeMCU's IP address in the actions.py file at the indicated location.  

**FOR GUIDELINES ON MODIFYING THE ARDUINO CODE AND ACTIONS.PY FILE, FOLLOW THE FOLLOWING YOUTUBE VIDEO.**    

<a href="http://www.youtube.com/watch?feature=player_embedded&v=ae0iwJ62uaM
" target="_blank"><img src="http://img.youtube.com/vi/ae0iwJ62uaM/0.jpg"
alt="Detailed Youtube Video" width="400" height="250" border="10" /></a>


***

### Command syntaxes for  Internet Radio Streaming, Music Streaming from YouTube and  Voice over NodeMCU control:  

Default keyword for streaming radio is **'tune into'**. For example, **tune into Radio 2** command will open the corresponding radio stream listed in the actions.py file.    

Default keyword for playing music from YouTube is **'stream'**. For example, **stream I got you** command will fetch Bebe Rexha's I Got You from YouTube.  

Default keyword for controlling NodeMCU is **'wireless'**. In conjunction with the keyword, secondary words 'on' and 'off' need to be used and also the Device names assigned in the **'devname'** variable in actions.py script. For example, **wireless device 1 on** will raise the corresponding GPIO on the NodeMCU high and **wireless device 1 off** will raise the corresponding GPIO on the NodeMCU low. 