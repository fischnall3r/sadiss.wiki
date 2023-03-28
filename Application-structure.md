This article does not reflect the current state of SADISS and needs to be updated.
# Structure of the SADISS network:

## Technology used
server

***

clients

***

sync-server

***


# Structure of a SADISS performance
Every piece to be played back via SADISS need to be fully prepared beforehand.
It is helpful to think of SADISS tracks as the equivalent of scores for orchestral or choir compositions or the script to a given play.

Track need to be uploaded

ADD information on track structure and setting

choir / partials / tts (and rate)

and synthesis waveform

Upload partials file and TTS files if part of the track.



## Audio synthesis
It is important to understand that the SADISS server does not distribute audio-files but rather information about what frequencies the individual clients registered (Smartphones, tablets, laptops) shall synthesize.

This information is uploaded to the SADISS server structured in a specific format in .txt files. 
This format we borrowed from a classic tool for the analysis and re-synthesis of audio called Spear.

A very basic SADISS synthesis track containing one single, very short partial looks like this:

 

Text-to-speech synthesis