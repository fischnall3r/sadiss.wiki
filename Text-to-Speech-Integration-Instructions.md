Text-to-Speech integration is possible either in SOUND SYSTEM or CHOIR mode.

Text to be synthesized by the SADISS clients needs to be uploaded to SADISS tracks in .SRT-format. 

# Text-to-Speech integration using timeline based software via SRT protocol

Secure Reliable Transport (SRT) is an open source video transport protocol widely used for subtitling applications mainly in the video and movie production domain. It also allows for easy interchange between common software tools for subtitling. Using SRT for our TTS integration allows a wide range of options working with timeline based software such as Reaper and DaVinci Resolve.
 
## Organizing TTS events with REAPER
Reaper is a DAW (Digital Audio Workstation) software that is capable of providing a timeline based audio production workflow, including multitrack recording in midi and audio format. Also it is possible to customize Reaper via the script language ReaScript for modifying and extending its functionality.

Reaper offers a perfect integration when working with SADISS from a compositional perspective and is able to provide the organization of all relevant timeline based events. REAPER is also providing all required formats for exporting data for the SADISS workflow.

Raymond Radet (X-Raym, https://www.extremraym.com/en/) has published a solution for using Reaper as a subtitle editor on the base of Text Items, ReaScript and the SRT protocol. The script is based on a script from Hector Corcin (HeDa, https://reaper.hector-corcin.com/).
[https://www.extremraym.com/en/reaper-v5-text-items/ ](https://www.extremraym.com/en/reaper-v5-text-items/)
Please take also a look at their great work, there are plenty of sripts for extending Reaper in diverse directions.
The idea is basically using text items as content containers, that can later be exported as SRT files with the correct timeline position. There is also an option to import SRT files for further editing. 
This solution is fitting very well also for the purpose of organizing TTS Events when working with SADISS in REAPER.

<img width="1179" alt="reaper_tts_srt" src="https://user-images.githubusercontent.com/110396179/228571487-c83366ef-a5d8-4315-b601-40ad10b1f3e3.png">


### SADISS REAPER TTS Script Pack
For the integration of TTS with the use of REAPER, we thankfully collected all required scripts and extensions and bundled them into a SADISS REAPER TTS Script Pack, that is ready to use. Keep in mind to look for updated versions in the given resources. It also includeds a REAPER template.


[Download SADISS REAPER TTS Script Pack >](https://github.com/wildyeast/sadiss/files/11102155/sadiss_reaper_tts_scriptpack_.zip)

 
### Installing and usage how to:

**Install Reaper latest version**
Resource: https://www.reaper.fm/download.php

 
**Search for Reaper resources in Reaper:**
Options/show Reaper resource path 
for installing scripts and extensions

 
**Install the appropriate**

SWS Extensions 
for your system
Resource: https://sws-extension.org/

 
**Install script**

js_ReaScriptAPI 
by Julian Sander
copy the appropriate file for your system to REAPER's /UserPlugins directory
Resource: https://forum.cockos.com/showthread.php?t=212174

 
**Install script:**

HeDa_X-Raym_Export selection as SRT subtitles with offset.lua 
copy the appropriate file to REAPER's /Scripts directory

 
**To load a script within Reaper:**

Open Actions/Show Action List
Hit „New action“ then select the lua script you like to load selecting „Load script“ (in this case: HeDa_X-Raym_Export selection as SRT subtitles with offset.lua)
Reaper will then set a reference to the location of the script file.

 
### Using the SRT export Script:
In Reaper select a track of a specific language (like shown in the template) and export to SRT:
Actions/show action list/Script: HeDa_X-Raym_Export selection as SRT subtitles.lua/ hit „run“
Select a filename and save.
IMPORTANT: Before running the script the timeline cursor should be set to the start position, otherwise the offset of events that not starting at zero could be confused. And make sure that no item except the track is selected,


## Organizing TTS events with DaVinici Resolve Pro
Another option of organizing TTS Events in a timeline is to work with software for video and movie production. In this domain using the SRT protocol and also subtiteling in general is mostly implemented in all different kinds of software like DaVinci Resolve, Premiere Pro or specific subtiteling tools like Aegisub.
DaVinici Resolve is a software product by Black Magic Design and offers a typical workflow for timeline based video and movie production. Therefore it is capable of creating Subtitle tracks out of the box.
https://www.blackmagicdesign.com/at/products/davinciresolve/

<img width="1265" alt="davinci_resolve_pro_tts_srt" src="https://user-images.githubusercontent.com/110396179/228577098-ea3ea571-a3b8-4d27-805a-0ce853364248.png">


[Download SADISS DaVinci TTS Template >](https://wiki.sadiss.net/sadiss_davinci_tts_template.zip)
 
Installation and usage how to:
Download DaVinci Resolve Free Version
https://www.blackmagicdesign.com/products/davinciresolve
 
Subtitles 
Create:
In edit view, Right click on Tracks
Ad Subtitle Track
Place Subtitle Items
 
Import SRT (Subtitles):
Pull SRT file to Media Pool per drag and drop
Then place file into timeline per drag and drop
 
Export SRT (Subtitles):
File/Export/Subtitle

## Know issues re. Multi-Language Text-To-Speech synthesis:
We found that Samsung Android phones sometimes synthesize non-English speech with a heavy English accent. 
To remedy this you will have to change the language synthesis engine to Google's engine.
See ['Known Issues'](https://github.com/wildyeast/sadiss/wiki/Known-Issues#multi-language-text-to-speech-synthesis) to learn how to do this.
