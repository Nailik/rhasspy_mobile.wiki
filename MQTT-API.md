The MQTT API subscribes and publishes to a given in Configuration - MQTT.
More information can be found on the [rhasspy mqtt api documentation](https://rhasspy.readthedocs.io/en/latest/reference/#mqtt-api).  
Some topics limited in functionality, **Unsupported** means that those values are ignored.  
SiteId has to match the site ID in the Configuration in order for any topic to be recognized.  
If there is a running session also the session ID has to mach the current session.

# Subsriptions


### `hermes/dialogueManager/startSession`
Starts a new dialogue session (done automatically on hotword detected)
siteId: string = "default" - Hermes site ID

Acts like a hotWord/wakeWord was detected.

**Unsupported**  
init: object - JSON object with one of two forms:
customData: string? = null - user-defined data passed to subsequent session messages

	
### `hermes/dialogueManager/sessionStarted`
Indicates a session has started
sessionId: string - current session ID
siteId: string = "default" - Hermes site ID

Used by MQTT Dialogue Management.

**Unsupported**  
customData: string? = null - user-defined data (copied from startSession)
	



### `hermes/dialogueManager/endSession`
Requests that a session be terminated nominally
sessionId: string - current session ID (required)

Closes current session like after intent handling.

**Unsupported**  
text: string? = null - sentence to speak using text to speech
customData: string? = null - user-defined data (overrides session customData if not null)



### `hermes/dialogueManager/sessionEnded`
Indicates a session has terminated
sessionId: string - current session ID
siteId: string = "default" - Hermes site ID
Response to hermes/dialogueManager/endSession or other reasons for a session termination

Used by MQTT Dialogue Management.

**Unsupported**  
termination: string reason for termination (required), one of:
nominal
abortedByUser
intentNotRecognized
timeout
error
customData: string? = null - user-defined data (copied from startSession)


	
### `hermes/hotword/toggleOn`
Enables hotword detection
siteId: string = "default" - Hermes site ID

Can be used to turn on hotWord detection, current setting is visible in App Settings.

**Unsupported**  
reason: string = "" - Reason for toggle on
	
	

### `hermes/hotword/toggleOff`
Disables hotword detection
siteId: string = "default" - Hermes site ID

Can be used to turn off hotWord detection, current setting is visible in App Settings.

**Unsupported** 
reason: string = "" - Reason for toggle off
	
	
### `hermes/hotword/<wakewordId>/detected`
Indicates a hotword was successfully detected
siteId: string = "default" - Hermes site ID
sessionId: string? = null - current session ID (Rhasspy only)
sendAudioCaptured: bool? = null - if not null, copied to asr/startListening message in dialogue manager

**Unsupported** 
wakewordId: string - wake word ID (part of topic)
modelId: string - ID of wake word model used (service specific)
modelVersion: string = "" - version of wake word model used (service specific)
modelType: string = "personal" - type of wake word model used (service specific)
currentSensitivity: float = 1.0 - sensitivity of wake word detection (service specific)
	
	
### `hermes/asr/startListening`
Tell ASR system to start recording/transcribing
siteId: string = "default" - Hermes site ID
sessionId: string? = null - current session ID
sendAudioCaptured: bool = false - send audioCaptured after stop listening (Rhasspy only)

**Unsupported** 
stopOnSilence: bool = true - detect silence and automatically end voice command (Rhasspy only)
wakewordId: string? = null - id of wake word that triggered session (Rhasspy only)
	
	
### `hermes/asr/stopListening`
Tell ASR system to stop recording
Emits textCaptured if silence has was not detected earlier
siteId: string = "default" - Hermes site ID
sessionId: string = "" - current session ID
	
	
### `hermes/asr/textCaptured`
Successful transcription, sent either when silence is detected or on stopListening
text: string - transcription text
siteId: string = "default" - Hermes site ID
sessionId: string? = null - current session ID

**Unsupported** 
likelihood: float - confidence from ASR system
seconds: float - transcription time in seconds
wakewordId: string? = null - id of wake word that triggered session (Rhasspy only)
asrTokens: [[object]]? = null - details of individual tokens (words) in captured text (also see
	
	
### `hermes/error/asr`
Sent when an error occurs in the ASR system
siteId: string = "default" - Hermes site ID
sessionId: string? = null - current session ID,

**Unsupported** 
error: string - description of the error
context: string? = null - system-defined context of the error
	
	
### `hermes/intent/<intentName>`
Sent when an intent was successfully recognized
siteId: string = "default" - Hermes site ID
sessionId: string = "" - current session ID

The complete JSON is being send to the intent Handling Service when dialogue management is set to local.
	
### `hermes/nlu/intentNotRecognized`
Sent when intent recognition fails
input: string - text from query (required)
id: string? = null - unique id for request (copied from query)
siteId: string = "default" - Hermes site ID
sessionId: string? = null - current session ID
	

### `hermes/handle/toggleOn`
(see)[https://rhasspy.readthedocs.io/en/latest/services/#input-messages_5]
Enable intent handling, current setting is visible in App Settings - Device.

	
### `hermes/handle/toggleOff`
(see)[https://rhasspy.readthedocs.io/en/latest/services/#input-messages_5]
Disable intent handling, current setting is visible in App Settings - Device.
	
	
### `hermes/audioServer/<siteId>/playFinished`
Indicates that audio has finished playing
Response to hermes/audioServer/<siteId>/playBytes/<requestId>
siteId: string - Hermes site ID (part of topic)
id: string = "" - requestId from request message
	
	
### `hermes/audioServer/toggleOff`
Disable audio output
siteId: string = "default" - Hermes site ID

Disable audio output, current setting is visible in App Settings- Device.
	
### `hermes/audioServer/toggleOn`
Enable audio output
siteId: string = "default" - Hermes site ID

Enableaudio output, current setting is visible in App Settings - Device.
	
	
### `rhasspy/audioServer/setVolume`
Set the volume at one or more sites
volume: float - volume level to set (0 = off, 1 = full volume)
siteId: string = "default" - Hermes site ID

Can be used to set (local) volume, current setting is visible in App Settings - Device.

# Published

### `hermes/dialogueManager/sessionStarted`
	
	
### `hermes/dialogueManager/sessionEnded`
	
	
### `hermes/dialogueManager/intentNotRecognized`
	
	
### `hermes/asr/startListening`
	
	
### `hermes/asr/stopListening`
	
	
### `hermes/asr/textCaptured`
	
	
### `hermes/error/asr`
	
	
### `rhasspy/asr/<siteId>/<sessionId>/audioCaptured`
	
	
### `hermes/audioServer/<siteId>/audioFrame`
	
	
### `hermes/hotword/default/detected`
	
	
### `hermes/error/hotword`
	
	
### `hermes/nlu/query`
	
	
### `hermes/tts/say`
	
	
### `hermes/audioServer/<siteId>/playBytes/<requestId>`
	
	
### `hermes/audioServer/<siteId>/playFinished`
	
	