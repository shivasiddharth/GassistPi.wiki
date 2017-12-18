## Indicators for Google Assistant's listening and speaking activity and Neopixel as an indicator  
Connect LEDs with colours of your choice to GPIO05 for Listening and GPIO06 for Speaking Events.

For Neopixel as activity indicator:  
1. Change the Pin numbers in the given sketch according to your board and upload it.  

2. Follow the circuit diagram given.  

## Pushbutton to stop music, radio and RSS feed playback  
Connect a pushbutton between GPIO23 and Ground. Using this pushbutton, now you can stop the music or radio playback.   
   
## Voice control of GPIOs, Servo motor and Shutting down of Pi  
The default GPIO and shutdown trigger word is **trigger**. It should be used in conjunction with the commands for controlling the GPIOs, servo and for safe shutdown of Pi.

It has been intentionally included to prevent control actions due to false positive commands. If you wish to change the trigger word, you can replace the **'trigger'** in the main.py and assistant.py code with your desired trigger word.

If you wish to change the keyword, you can replace the **'motor'** in the action.py script with your desired keyword for the motor.

For ease of use, GPIO numbers have been assigned variable names of day to day use like, 'kitchen lights', 'bathroom lights' and 'bedroom lights'. Please refer to the GPIO allocation table given here, or the actions.py file for noting the pins used.

***

### Command syntaxes for Shutdown by Voice, GPIO Control and Servo Motor Control:   
For safe shutdown of the pi, command is: **trigger shutdown**  

The default **keyword for servo motor is 'motor'**. For example, the command **trigger motor 90** will rotate the servo by 90 degrees.  

For control of GPIOs, **keyword is the variable name assigned to the GPIO** and additional words on and off are needed to raise the pin high or low respectively. For example, the command **trigger bathroom lights on** will raise the corresponding GPIO high and the command **trigger bathroom lights off** will raise the corresponding GPIO low.  

***

> THE ACTIONS SCRIPT OF THIS PROJECT IS DIFFERENT FROM AIY KIT's SCRIPT, COPY PASTING THE COMMANDS FROM AIY's ACTION SCRIPT WILL NOT WORK HERE. FOR A BETTER UNDERSTANDING OF THE ACTIONS FILE, FOLLOW THE FOLLOWING YOUTUBE VIDEO.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=-MmxWWgceCg
" target="_blank"><img src="http://img.youtube.com/vi/-MmxWWgceCg/0.jpg"
alt="Detailed Youtube Video" width="400" height="250" border="10" /></a>