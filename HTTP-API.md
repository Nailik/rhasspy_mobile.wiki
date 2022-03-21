The HTTPAPI can be called on port 12101.
More information can be found on the [rhasspy http api documentation].(https://rhasspy.readthedocs.io/en/latest/reference/#http-api)
Some endpoints are limited in functionality, **Unsupported** means that those values are ignored.

# Endpoints



### `/api/listen-for-command`
**POST** to wake Rhasspy up and start listening for a voice command  
Acts like a hotWord/wakeWord was detected.

**Unsupported**  
Returns intent JSON when command is finished  
?nohass=true - stop Rhasspy from handling the intent  
?timeout=<seconds> - override default command timeout  
?entity=<entity>&value=<value> - set custom entities/values in recognized intent



### `/api/listen-for-wake`
**POST** "on" to have Rhasspy listen for a wake word  
**POST** "off" to disable wake word  

Can be used to turn on/off hotWord detection, current setting is visible in App Settings

**Unsupported**  
?siteId=site1,site2,... to apply to specific site(s)



### `/api/play-recording`
**POST** to play last recorded voice command  
Will be played locally and ignores Audio Output in configuration settings.

**GET** to download WAV data from last recorded voice command  
returns latest recording including wav header




### `/api/play-wav`
**POST** to play WAV data

Plays audio with the service defined as Audio Output in configuration settings.

**Unsupported**  
Make sure to set Content-Type to audio/wav  
?siteId=site1,site2,... to apply to specific site(s)





### `/api/set-volume`
**POST** to set volume at one or more sites
Body text is volume level (0 = off, 1 = full volume)

Can be used to set (local) volume, current setting is visible in App Settings - Device.

**Unsupported:**
?siteId=site1,site2,... to apply to specific site(s)




### `/api/start-recording`
**POST** to have Rhasspy start recording a voice command

Start listening for command.  
If Configuration - Dialog Mangement is set to local it will also handle further processing of recording (speech to text, intent recognition, intent handling).
but doesn't behave like wakeWord/hotWord detected. This will not start an active session with a session id.




### `/api/listen-for-command`
**POST** to wake Rhasspy up and start listening for a voice command
If Configuration - Dialog Mangement is set to local it will behave like a wakeWord/hotWord was detected.
Starts a session with session id.

**Unsupported**
Returns intent JSON when command is finished
?nohass=true - stop Rhasspy from handling the intent
?timeout=<seconds> - override default command timeout
?entity=<entity>&value=<value> - set custom entities/values in recognized intent



### `/api/stop-recording`
**POST** to have Rhasspy stop recording and process recorded data as a voice command.

Stops recording voice command (like silence detected). 
If Configuration - Dialog Mangement is set to local it will also handle further processing of recording (speech to text, intent recognition, intent handling).

**Unsupported**
Returns intent JSON when command has been processed  
?nohass=true - stop Rhasspy from handling the intent  
?entity=<entity>&value=<value> - set custom entity/value in recognized intent  



  
# Websocket
https://rhasspy.readthedocs.io/en/latest/reference/#websocket-api
not supported yet