CHOIR mode establishes stable relationships between partial & TTS voice and individual client (determined by QR scanned):

<img width="400" alt="Choir_partials-phones" align="center" src="https://github.com/wildyeast/sadiss/assets/110396146/fb630d10-92ba-4ef7-a835-23580ca84628">

For **audio** this means that in choir mode SADISS distributes the data of only one single partial-ID to individual registered client.

For **Text-To-Speech synthesis** this means that individual .SRT text tracks are distributed to the different voices of the choir.

# Audio in CHOIR mode
For this to work, the following things need to be in place:
The SADISS track to be played back in CHOIR mode need to be structured in a very specific way. (It is not enough simply to export an .sdif file from [Spear](https://www.klingbeil.com/) in ‘Text - Resampled Frames’ format.) See details below.

The individual clients need to register with one specific voice-ID to the performance. This voice-ID is encoded in the QR-Codes of CHOIR performances. Please refer to [[Creating QR Codes]] on how this is done. CHOIR tracks need to be defined as such in the performance interface's create/edit track panel by ticking the checkbox ‘Choir’. 

## The format of a SADISS track file for ‘choir mode’:
A quick example you can find below.
In it 4 voices are playing back one partial each (partials 1 - 4). 

<img width="609" alt="Bildschirm­foto 2023-03-29 um 18 22 00" src="https://user-images.githubusercontent.com/110396179/228604547-39ab3ade-5832-4a4b-bfa7-cf3860f8c0c0.png">


## The workflow for the creation of a partial file suitable for CHOIR mode:
Create a Midi session in any DAW capable of exporting MIDI Format 1 (we successfully tested this in Apple LOGIC and in Reaper; in e.g. Ableton Live is not possible). 

1. Ensure to create one individual track for each voice of the SADISS choir planned.
2. Each single track can contain exclusively Midi note events (i.e. NoteOns & NoteOffs). 
3. Make sure each track is strictly monophonic (no overlaps of notes)
4. The maximum number of Note Events per Track is approx. 6000.
5. Make sure your first track really is track no. 1 (top-track in your DAW)
6. Export all Midi Tracks from your session to one single Midi file [format 1]. Please refer to the documentation of your DAW on details how this is done.
7. Transcode this Midi file with the help of a Max-patch or the Standalone version thereof into the SADISS partial format as seen below.  
8. Save the resulting file containing partial information file with the extension .txt.

The interface of this very basic patch you can see below. To download it (either as [Max](https://cycling74.com/products/max) patches or as a [Standalone](https://cloud.bruckneruni.at/index.php/s/F72YJoXX3mXxdgE) app (OSX only).

![image](https://user-images.githubusercontent.com/32699708/222523280-1fd404e1-896a-4200-902f-607c26969f42.png)
Fig. 1: Interface of the Midi2Sadiss.app

You can set an ADSR envelope which will be applied as volume envelope to all note events.

9. Open the resulting txt file in Spear (https://www.klingbeil.com/spear/) to see if all went well.
10. Transcode your file in Spear from 'partials' to 'frames' format. To do this, set the export format to 'Text-frames' and export the data as a new text file using the 'Export' function from the 'Files' Menu.

<img width="495" alt="Screenshot 2024-09-18 at 16 07 04" src="https://github.com/user-attachments/assets/9f02aa49-6eca-4009-8eb5-20ba53014d1b">
 
Text-To-Speech Synthesis in choir mode:
Choir mode supports the integration of Text-To-Speech Synthesis. 
To cater for the different voices available, the .json files need to contain specific information on which voice of the choir is to speak.
Information on how to use TTS in sound system and choir mode you can find [here](https://wiki.sadiss.net/text-to-speech).

# Text-To-Speech Synthesis in CHOIR mode

For choir mode you will have to prepare individual .SRT files for each voice of the choir. The content of these different files will need to be co-ordinated to each other. You can use Reaper or DaVinci Resolve to assist you in the creation of such 'polyphonic' set of .SRT files (e.g. one SRT containing only Juliet's, the other containing only Romeo's lines). In case you want to give your participants a choice of languages to perform in, you will have to provide a full set of .SRT files for each language.

Please go to the [Text To Speech Integration Instructions](https://github.com/wildyeast/sadiss/wiki/Text-to-Speech-Integration-Instructions) to learn more about how to generate .SRT files.