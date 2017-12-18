## Parcel Tracking  
Regsiter for a free account with Aftership at https://www.aftership.com gnereate an API number and add parcels to the tracking list.  
The generated API number should be added to the actions.py script at the indicated location. For a better understanding follow the attached youtube video.  

<a href="http://www.youtube.com/watch?feature=player_embedded&v=WOyYL46s-q0
" target="_blank"><img src="http://img.youtube.com/vi/WOyYL46s-q0/0.jpg"
alt="Detailed Youtube Video" width="400" height="250" border="10" /></a>

## Reading RSS Feeds  
The links for RSS Feeds that need to be read are declared in the actions.py script.

***

### Command syntaxes for Tracking Parcels and Reading out RSS Feeds:  
Default keyword for parcel tracking is **'parcel'**. For example, by using the command **track my parcels** you can listen to the status of all your parcels added in the Aftership dashboard.

Default keywords for playing RSS feeds is **feed** or **news** or **quote**. Example usage, **top tech news** will play the top technology news, **top world news** will play top news related to different countires, **top sports news** will play the top sports related news and **quote of the day** will give some quotes.

**numfeeds** variable within the feed function in actions.py file is the feed limit. Certain RSS feeds can have upto 60 items and **numfeeds** variable limits the number of items to stream. The default value has been set to 10, which if you want can change. 

Do not mix the commands with **Play** as that has been associated with other custom actions.   

