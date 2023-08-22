SADISS distributes instruction data regarding audio synthesis to its registered client running on smartphonesphones to make them work together as a multi-channel sound system. 

This page describes the process of creating audio instruction data.

SADISS does not deal with audio files as such. SADISS clients act as speech and audio synthesizers centrally controlled and synchronized by the SADISS server. For the audio synthesis, different components of the overall sound (referred to as _partials_) are synthesised on the individual clients. These different partials add up in mid-air to the SADISS track's overall sound in a rather spatial, physical additive synthesis process.

There are two different ways to create instruction data for audio synthesis by the SADISS clients: 
* from audio files (such as recordings, etc.)
* from Midi data (symbolic representation)


## Why partials?

If you analyse complex sounds, you ll find them to be composed of many simple periodic waves, like sine waves. Each wave with a certain amplitude and frequency and duration. Like it is done in the Fourier Analysis.  A partial is one of the sine waves of which a complex tone is composed of. 

The SADISS server distributes these partials distributed to all clients currently register with it. And as different partials are resythsized by different phones the spectral sound can unfold into a sea of sound.

see → [The workflow for Audio](https://github.com/wildyeast/sadiss/wiki/Sound-system-instructions#the-workflow-for-audio) below.

In the track's property's dialogue you can choose between the waveform to use in re-synthesis:
* sine
* square
* saw
* triangle
 
Be aware that 'porper' resynthesis takes place only with sine wave oscillators, but it still makes sense to experiment with the other wavetables, they of course do have a significant influence on the overall resulting sound.


### Midi tracks

You can also produce Midi compositions and diffuse them via SADISS clients. At the moment the Midi workflow is FAR from smooth and only recommended for those knowing their way around.

→ see [The workflow for Midi](https://github.com/wildyeast/sadiss/wiki/Sound-system-instructions#the-workflow-for-midi) at the bottom of this page.


## The workflow for Audio

To distribute partials to smartphones it is necessary to create a text file containing the partials of the musical track we developed for a performance. 

### SPEAR?
SPEAR is an application for audio analysis, editing and synthesis developed by Michael Klingbeil that lends itself well to our effort.  The analysis procedure (which is based on the traditional McAulay-Quatieri technique) attempts to represent a sound with many individual sinusoidal tracks (partials), each corresponding to a single sinusoidal wave with time varying frequency and amplitude.

You can download Spear [here](https://www.klingbeil.com/spear/downloads/).


### How to  create a partials file in .txt-format (Instructions for macOS)

Once the software is launched, it is necessary to click on open to analyze the file that interests us.

![image](https://user-images.githubusercontent.com/32699708/222522965-09624cc1-5367-4d62-82df-c241eb549068.png)

Very complex audio files have many partials and to be able to reduce them you can follow the instructions below:

![image](https://user-images.githubusercontent.com/32699708/222523028-0c520ca6-54ba-4256-b955-24a799de2eb4.png)

Partials can be selected below the amplitude threshold or duration. 

![image](https://user-images.githubusercontent.com/32699708/222523114-b4738395-054a-4edb-996e-33d453a70472.png)

The selected partials can be deleted with "Clear".

![image](https://user-images.githubusercontent.com/32699708/222523216-12e8a456-845e-471e-8b48-0fb1638f0ce6.png)


To export a text file it is necessary to select it in the following way:
 
File/Export Format>/Text Resampled Frames

<img width="583" alt="sadiss_spear_export_set" src="https://user-images.githubusercontent.com/110396179/228585819-8688072d-58ba-4b64-854b-858d0950f90f.png">


The file is then ready to be exported. By clicking on "Export" the file will be directly saved on your desktop. 

The resulting .txt file, when opened in a TextEditor should look similar to this:

<img width="600" alt="Recorders_example_15s_reduced_txt-screenshot" src="https://github.com/wildyeast/sadiss/assets/110396146/fd6f726d-d1ab-491c-b224-99d5c6340059">

Check the partials-count and make sure it isn't some 6-digit number. Try to use them as efficiently as possible and reduce their nuber whenever possible.

### The format of the partial .txt file

As you can see, the .txt file contains

## The workflow for Midi

Create a Midi session in any DAW capable of exporting MIDI Format 1 (we worked with LOGIC. Reaper works as well. In Ableton is not possible), creating an individual track for each voice of the SADISS choir planned.

Track can only contain Midi note events (i.e. NoteOns & NoteOffs). The maximum number of Note Events per Track is approx. 6000.
Make sure each track is strictly monophonic (no overlaps of notes)!
Make sure your first track reallyis track no. 1 (top-track in your DAW)
Export all Midi Track from your session to one single Midi file [format 1]. Please refer to the documentation of your DAW on details how this is done.

Transcode this Midi file with the help of a Max-patch or the Standalone version thereof into the SADISS partial format as seen below.  Save the midi file after dropping in the max patch with the extension .txt.The interface of this very basic patch you can see below. To download it (either as [Max](https://cycling74.com/products/max) patches or as a Standalone app (OSX only), go to:You can set an ADSR envelope which will be applied as volume envelope to all note events.

The format of the output file is identical to what [Spear](https://www.klingbeil.com/spear/) uses when exporting .sdif information as “Text Partials” you can use Spear to import the information and re-export using the 'Export As..' setting 'Text Re-Sampled Frames'.
This should give you a file you can upload to a SADISS track.

![image](https://user-images.githubusercontent.com/32699708/222523280-1fd404e1-896a-4200-902f-607c26969f42.png)

Fig. 1: Interface of the Midi2Sadiss.app