SADISS consists of:
* server
* client application running on smartphones
* a performance interface 

SADISS makes use of the [Motion Corporation](https://www.motioncorporation.com/main) timing service to synchronise the smartphones running the SADISS clients.


<img width="600" alt="Overview_StructureSadiss" src="https://github.com/wildyeast/sadiss/assets/110396146/92c17ee4-ad80-4a1d-bbb0-756031af96f9">

## Server
To run your own SADISS performances you will either have to have access to an existing installation of the SADISS server or to run your own server.
Information on how to setup your own SADISS sever you can find [here](https://github.com/wildyeast/sadiss/wiki/Setting-Up-a-SADISS-server).

During a SADISS performance the server keeps track of the clients registered and dynamically distributes information on the partials and text snippets to be distributed by the clients.



### Data formats:

**Audio:**
A SADISS audio track every 10 ms frames contains frequency/amplitude pairs for the list of all active partials.

An example containing the information distributed to the registered clients in the first 30ms of a track:

> 0.000000 1 0 1567.367432 0.000391

> 0.010000 1 0 1566.510986 0.001300

> 0.020000 5 0 1565.874268 0.003313 4 4699.596191 0.000108 3 6270.289551 0.000134 2 7835.834961 0.000085 1 10969.394531 0.000137

In _Choir_ mode, fixed relations between individual client and partial IDs are established. For this to work, each partial will need to extend over the entire track's duration.

**Text-To-Speech (TTS) Synthesis:**
SADISS uses .SRT files to sequence speech synthesis. It is possible to upload different .SRTs containing text in different languages to enable multi-lingual performance.
In choir mode utilising TTS, for each voice an individual SRT-file will need to be uploaded. For multi-lingual tracks multiple SRTs for each voice are needed.

## Client applications
To be able to listen to tracks you will need to download and install the client apps which are available from [Google Play Store](https://play.google.com/store/apps/details?id=net.sadiss.app&pcampaignid=web_share) and [Apple App Store](https://apps.apple.com/es/app/sadiss-client/id1670003024?l=en).

In case you wonder: The app developer listed there is '[Lukas Heinrich Bindeus](https://apps.apple.com/es/developer/lukas-heinrich-bindeus/id1669639530?l=en-GB)', not the Anton Bruckner University. This was done for purely practical reasons.

The user interaction with the SADISS app is very basic. Users, after starting the app, are asked to scan a QR code to register them in a SADISS performance. 
In case the particular performance requests user input regarding the selection of the language or manual sync setting ('expert mode') the user will have to set parameters accordingly.
For most performances a simple scanning of the QR will take users into 'registered' mode.

## Performance interface
SADISS distinguishes between **tracks** and **performances**, where performances contain tracks.

### Tracks
Tracks contain the information on partials and and Text-To-Speech synthesis.
To create a new track you will have to upload a .txt file containing the partials to be synthesised by the clients as well as the SRT-files for the Text-To-Speech synthesis.
It is possible for a track to contain only partial- or TTS-information.
 

In the track dialogue you will also be able to set the waveform to use for synthesis. The following waveforms are available: sine, square, saw, triangle

How to create and edit partial files : [[Sound system instructions]]

How to create SRT files: [Text To Speech Integration Instructions](https://github.com/wildyeast/sadiss/wiki/Text-to-Speech-Integration-Instructions)

In **choir mode**, you will have to upload partial- and SRT-files for each voice individually. For choir tracks containing more than one language, for each voice a seperate SRT file for each language will have to be uploaded.

The tracks are then arranged in **performances**. 

### Performances
From within a performance tracks can be started, stopped or looped.

### QR-Codes
SADISS uses information encoded in QR-Codes to link a client's app to a specific performance.
The **QR codes** to be scanned using the SADISS client apps are to be generated from within the 'performance' page of the performance interface.

## sync-server
Many thanks to the people of [Motion Corporation](https://www.motioncorporation.com/main) for letting use use their brilliant timing.