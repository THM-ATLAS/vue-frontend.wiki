Located at `/notifications/`     
If a user has unread notifications, a badge will be displayed next to their name in the navbar. The notification count will be updated every 30 seconds.  
   
ATLAS supports a variety of notifications types. At the moment, these are:  
1: `Exercise uploaded`   
2: `Exercise edited`  
3: `Submission rated`  
4: `Module updated`  
5: `Global`   
  
The first four types are triggered when the respective action happens on a ressource the user is connected to (enrolled in the module, uploader of the submission). They will open a popup dialog when clicked that features a button to take users to the respective resource and some text content.  
Global notifications will open in a popup dialog when clicked. They can be used by admins to send news to all users of the site. Frontend support to send notifications via the admin area is not yet implemented.
  
Planned features are:
- allowing users to subscribe and unsubscribe to different notification types 
- enabling email notifications    
- push notifications