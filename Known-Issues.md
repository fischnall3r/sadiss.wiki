### Timing
Considering that in real-life situation we are dealing with an enormous number of different hardware/OS combinations in smartphones, integrating large numbers of participants into SADISS will always remain a challenge.
One of these challenges clearly regards timing, especially differences in latencies (we measured up to 350 ms) between different smartphones.

In case you missed it, please re-visit our [fair warning](https://github.com/wildyeast/sadiss/wiki/Overview-%E2%80%90-What-is-SADISS%3F#fair-warning). Should you be looking for a solution for exactly resynthesizing a given sound over smartphones, SADISS might not be the tool for you. But the fact alone that SADISS clients might be spread out through a large venue renders the idea of hyper-exact timing highly theoretical anyway.

To cater for tighter timing needs, we introduced [[Expert mode | Expert mode]]. We recommend it only for fairly controlled settings that include ample time for rehearsals with a somewhat defined ensemble.

**2 Second delay from clicking 'Start' to hearing sound**

There is a 2 second delay between hitting the #play' button on the server's performance interface to audio coming from the registered SADISS clients.

### File Size limitations
SADISS has been tested with partial-files containing a maximum of 100.000 partials and a file size of approx. 50Mb.


### Multi-language Text-To-Speech Synthesis
We found that some Samsung phones speak non-English languages with very heavy English accent. This we managed to circum-navigate by changing the following Android system settings:

General Management > Text-to-speech output -> select 'Speech Services by Google'


### Max no. of partials
Right now the number of partials to be synthesised by an individual client at any given time is limited to 16. This we do in a attempt not to overload the elderly phones registered. While testing a track with very small numbers of phones registered (1 or 2 ..) this might audibly limit the spectrum synthesised.

It is always a good idea though to reduce the number of partials as much as possible.

### Interaction with audience members willing to join SADISS (Onboarding)
* Ensure there is enough time to onboard people.
* Make sure you display all information on how to join SADISS in a structured way.
* Try to incorporate the onboarding process into the performance

### In case scanning of QR-codes does not work
In case after tapping 'SCAN QR-CODE' you do not see the camera image appearing on screen but just white, check if the SADISS client app has the permission to use the camera. (Some audience members deny use of the camera after the app's first start without even thinking or noticing.)

You can change the app permissions manually: 

* For Android: Android system setting > Apps > SADISS client > permissions
* For iOS: iOS system settings > scroll down at the Apps > SADISS client > allow camera

**ALSO:** Try to avoid situation where participants are asked to scan QR-codes from screen. Especially for some older, cheaper phones this does not work well at all slowing the whole process down considerably.