SADISS consists of:
* **Server**
* **Dashboard**
* **Client application**

SADISS makes use of the [Motion Corporation](https://www.motioncorporation.com/main) timing service to synchronise the smartphones running the SADISS clients.


<img width="600" alt="Overview_StructureSadiss" src="https://github.com/wildyeast/sadiss/assets/110396146/92c17ee4-ad80-4a1d-bbb0-756031af96f9">

## Server

During a SADISS performance the server keeps track of the clients registered and dynamically distributes information on the partials and text snippets to be synthesised by the clients.

* **Sync-server**

Many thanks to the people of [Motion Corporation](https://www.motioncorporation.com/main) for letting us use their brilliant timing.

To run your own SADISS performances you will either have to have access to an existing installation of the SADISS server or to run your own server.
Information on how to setup your own SADISS sever you can find [here](https://github.com/wildyeast/sadiss/wiki/Setting-Up-a-SADISS-server).


### Data formats used by SADISS


* **Audio Data**

SADISS uses .txt files to integrate audio synthesis. A SADISS audio track contains for every 10ms frequency/amplitude values for all currently active partials.

An example containing the information distributed to the registered clients in the first 30ms of a track:

> 0.000000 1 0 1567.367432 0.000391

> 0.010000 1 0 1566.510986 0.001300

> 0.020000 5 0 1565.874268 0.003313 4 4699.596191 0.000108 3 6270.289551 0.000134 2 7835.834961 0.000085 1 10969.394531 0.000137

In **sound system mode** this information about partials to be synthesised is distributed dynamically to all registered clients with the use of just one .txt file. More about  **partials** you find in ‘Sound System instructions’ > [Why partials?](https://github.com/wildyeast/sadiss/wiki/Sound-system-instructions#why-partials)

In **choir mode**, fixed relations between individual client and partial IDs are established. In order to reach fixed relations between individual client partial files cannot be simple results from audio analysis, in which each partial is numbered continuously, but organise partial information accordingly.

* **Text-To-Speech Synthesis (TTS)**

SADISS uses .SRT files to integrate speech synthesis. It is possible to upload different .SRTs containing text in different languages to enable multi-lingual performance.

In **choir mode** utilising TTS, for each voice an individual SRT-file will need to be uploaded. For multi-lingual tracks multiple SRTs for each voice are needed. 

In **sound system mode** only one file is necessary. 


## Dashboard

SADISS Dashboard distinguishes between **tracks** and **performances**, where SADISS tracks can be arranged in performances. See the [Setting up the performance](https://github.com/wildyeast/sadiss/wiki/Setting-up-a-performance). 

### Tracks

Tracks contain the information necessary for audio and Text-To-Speech synthesis.

To create a new track, you will have to upload a .txt file containing the partials to be synthesised by the clients as well as the .SRT-files for the Text-To-Speech synthesis to the SADISS Dashboard.
It is possible for a track to contain only partial- or TTS-information.

Audio synthesis can use the following waveforms: sine, square, saw, triangle.

How to create and edit partial .txt files for audio synthesis: [Sound system instructions](https://github.com/wildyeast/sadiss/wiki/Sound-system-instructions)

How to create SRT files: [Text To Speech Instructions](https://github.com/wildyeast/sadiss/wiki/Text-to-Speech-Integration-Instructions)

In **choir mode**, you will have to upload partial- and SRT-files for each voice individually. For choir tracks containing more than one language, for each voice a separate SRT file for each language will be required.


### Performances
A SADISS performance is a collection of tracks, which can be started, stopped or looped from within it. The SADISS clients are linked to a specific performance via the QR-code(s) scanned at the venue.

As an example the server runs a performance in the following way:

Every 1 second it distributes data on the partials to be distributed to all currently registered clients. The maximum number of partials synthesized by one client at a time is 16. The data for each partial consists of frequency/amplitude values for every 10ms.

TTS-data (basically short sequences of text) is distributed in similar manner. Once a text sequence is received by a client app it immediately starts synthesising it. This means that the time resolution for TTS sequences to start currently is 1 second.

It is helpful to think of SADISS tracks as the equivalent of scores for orchestra or choir compositions or the script to a given play. This is why every track needs to be fully prepared beforehand.


### QR-Codes

QR-Codes establish the link between client and performance, or to be more precise; between client app and its role within a specific SADISS performance.

SADISS uses information encoded in QR-Codes to link a client's app to a specific performance.
The **QR codes** to be scanned using the SADISS client apps are to be generated from within the 'performance' page of the performance interface.

SADISS QR-Codes contain information on:
* Name of the performance
* Choir YES/NO
* TTS languages available (to be selected by user)
* TTS default language
* If Choir: number & indiv. names of voices
* Expert mode YES/NO

More on the generation of [QR-Codes](https://github.com/wildyeast/sadiss/wiki/Creating-QR-Codes) within SADISS.


## Client application


To be able to hear SADISS tracks you will need to download and install the client apps to your smartphone(s). The SADISS client app is available from [Google Play Store](https://play.google.com/store/apps/details?id=net.sadiss_client.app) and [Apple App Store](https://apps.apple.com/es/app/sadiss-client/id1670003024?l=en).

In case you wonder: The app developer listed in the stores is '[Lukas Heinrich Bindeus](https://apps.apple.com/es/developer/lukas-heinrich-bindeus/id1669639530?l=en-GB)', not the Anton Bruckner University. This was done for purely practical reasons.

User interaction with the SADISS client app is very basic. Users, after starting the app, are asked to scan a QR code to register in a SADISS performance. 
In case the particular performance requests user input regarding the selection of the language or manual sync setting ('expert mode') the user will have to set parameters accordingly.
For most performances a simple scanning of the QR will take users into 'registered' mode.
