This article does not reflect the current state of SADISS and needs to be updated.

# The ‘Choir’ mode of Sadiss:

In contrast to the ‘sound system’ mode, in the ‘choir’ mode SADISS distributes one single partial to each individual registered client.

For this to work, the following things need to be in place:
The SADISS track to be played back in choir mode need to be structured in a very specific way. (It is not enough simply to export an .sdif file from [Spear](https://www.klingbeil.com/) in ‘Text - Partials’ format.) See details below.
The individual clients need to register with a specific partial_id to the performance (to make this easier, you can create different QR Codes for each of the files voice in https://sadiss.net/api/performances/
In the tracklist of the ‘performance’ tab (https://sadiss.net/api/performances/), the checkbox ‘Choir mode’ needs to be checked.
The format of a Sadiss track file for ‘choir mode’:
A quick example you can find below.
In it 4 voices are playing back one partial each (partials 0 - 3). Given each partial needs to contain the entire information to be played via one client, it needs to span the entire track, only scaling volume down to 0.000001 to become inaudible.
Please make sure that your partial numbering start from ‘0’ and then goes up one step each.



### The workflow:
Create a Midi session in any DAW capable of exporting MIDI Format 1 (we worked with LOGIG. Reaper works as well. In Ableton is not possible), creating an individual track for each voice of the SADISS choir planned.
Track can only contain Midi note events (i.e. NoteOns & NoteOffs). The maximum number of Note Events per Track is approx. 6000.
Make sure each track is strictly monophonic (no overlaps of notes)!
Make sure your first track reallyis track no. 1 (top-track in your DAW)
Export all Midi Track from your session to one single Midi file [format 1]. Please refer to the documentation of your DAW on details how this is done.
Transcode this Midi file with the help of a Max-patch or the Standalone version thereof into the SADISS partial format as seen below.  Save the midi file after dropping in the max patch with the extension .txt.
The interface of this very basic patch you can see below. To download it (either as [Max](https://cycling74.com/products/max) patches or as a Standalone app (OSX only), go to:
You can set an ADSR envelope which will be applied as volume envelope to all note events.
Since this format is identical to what Spear (https://www.klingbeil.com/spear/) uses when exporting .sdif information as “Text - Partials” you can use Spear to check if all went OK.

![image](https://user-images.githubusercontent.com/32699708/222523280-1fd404e1-896a-4200-902f-607c26969f42.png)
 

Fig. 1: Interface of the Midi2Sadiss.app
Text-To-Speech Synthesis in choir mode:
Choir mode supports the intergration of Text-To-Speech Synthesis. 
To cater for the different voices available, the .json files need to contain specific information on which voice of the choir is to speak.
Information on how to use TTS in sound system and choir mode you can find [here](https://wiki.sadiss.net/text-to-speech).