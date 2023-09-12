Text to be synthesized by the SADISS clients needs to be uploaded to SADISS tracks in .SRT-format. 
Text-to-Speech (TTS) integration is possible either in [SOUND SYSTEM](https://github.com/wildyeast/sadiss/wiki/Sound-system-instructions) or [CHOIR](https://github.com/wildyeast/sadiss/wiki/Choir-mode-instructions) mode.

_Secure Reliable Transport_ (**SRT**) is an open source video transport protocol widely used for subtitling applications mainly in the video and movie production domain. It also allows for easy interchange between common software tools for subtitling. SADISS uses the .SRT format for its TTS integration to allow for a wide range of editing tools from video as well as audio contexts to be used for prepared TTS content. 

In the following we will briefly describe how **Reaper** and [**DaVinci Resolve**](https://github.com/wildyeast/sadiss/wiki/Text-to-Speech-Integration-Instructions/_edit#organizing-tts-events-using-davinci-resolve) can be used to create .SRT-files for use within SADISS.
 
## Organizing TTS events using REAPER
Reaper is a DAW (Digital Audio Workstation) software that is capable of providing a timeline based audio production workflow, including multitrack recording in midi and audio format. Also it is possible to customize Reaper via the script language ReaScript for modifying and extending its functionality.

Reaper offers a perfect integration when working with SADISS from a compositional perspective and is able to provide the organization of all relevant timeline based events. REAPER is also providing all required formats for exporting data for the SADISS workflow.

Raymond Radet ([X-Raym](https://www.extremraym.com/en/)) has published a solution for using Reaper as a [subtitle editor](https://www.extremraym.com/en/reaper-v5-text-items/) on the base of Text Items, ReaScript and the SRT protocol. The script is based on a script from Hector Corcin ([HeDa](https://reaper.hector-corcin.com/)).

The idea behind it is to use text items as content containers, that can later be exported as SRT files with their correct timeline positions. There is also an option to import SRT files for further editing. This approach works well for organizing TTS events when working with SADISS in REAPER.

<img width="800" alt="reaper_tts_srt" src="https://user-images.githubusercontent.com/110396179/228571487-c83366ef-a5d8-4315-b601-40ad10b1f3e3.png">

### SADISS REAPER TTS Script Pack
For the integration of TTS with the use of REAPER, we thankfully collected all required scripts and extensions and bundled them into a SADISS REAPER TTS Script Pack, that is ready to use. Keep in mind to look for updated versions in the given resources. It also includeds a REAPER template.

Download the necessary SADISS Reaper TTS Script Pack and a template Reaper session to start working from [here](https://github.com/wildyeast/sadiss/files/11102155/sadiss_reaper_tts_scriptpack_.zip).

 
### Installing the necessary scripts for Reaper:
1. Install Reaper's [latest version](https://www.reaper.fm/download.php) 
2. Search for Reaper resources in Reaper: Options/'Show Reaper resource path for installing scripts and extensions'
3. Install the appropriate SWS Extensions for your system -Resource: https://sws-extension.org/
4. Install script '[js_ReaScriptAPI](https://forum.cockos.com/showthread.php?t=212174)' by Julian Sander:
copy the appropriate file for your system to REAPER's /UserPlugins directory
5. Install script: HeDa_X-Raym_Export selection as SRT subtitles with offset.lua 
copy the appropriate file to REAPER's /Scripts directory
6. To load the script within Reaper: Open _Actions/Show Action List_ . Select „New action“, then select the lua script _HeDa_X-Raym_Export selection as SRT subtitles with offset.lua_ . Reaper will then set a reference to the location of the script file.
 
### Exporting SRT files using the script mentioned above:
1. In Reaper select a track containing the text to be exported (like shown in the template session linked to above) to SRT.
2. Goto Actions > Show action list
3. There select script _HeDa_X-Raym_Export selection as SRT subtitles.lua_
4. In its dialogue, hit „run“
5. Select a filename and save.

IMPORTANT: Before running the script the timeline cursor should be set to the start position, otherwise the offset of events not starting at zero will be wrong. Also, make sure no other items but the one track to be exported are selected.

## Organizing TTS events using DaVinci Resolve
All major video editing softwares offer tools for editing .SRT files. 
The following section will briefly show, how this can be done in Black Magic Design's DaVinci Resolve. Its free version you can download [here](https://www.blackmagicdesign.com/products/davinciresolve).

<img width="800" alt="davinci_resolve_pro_tts_srt" src="https://user-images.githubusercontent.com/110396179/228577098-ea3ea571-a3b8-4d27-805a-0ce853364248.png"> 

[Download our SADISS DaVinci TTS Template Session>](https://wiki.sadiss.net/sadiss_davinci_tts_template.zip)
 
### Quick overview on working with subtitles in DaVinci Resolve: 
#### Create:
1. In edit view, Right click on Tracks
2. Add Subtitle Track
3. Place Subtitle Items
 
#### Import SRT-files:
1. Drag & drop .SRT-file into Media Pool
2. Drag file into timeline
 
#### Export SRT (Subtitles):
1. File>Export>Subtitle


#### IMPORTANT!
Before uploading to the SADISS server, please ensure that your .SRT-files **do not contain any formatting information**. 

When opened in a text editor, your .SRT-files should look similar to this:

<img width="400" alt="SRT_screenshot" src="https://github.com/wildyeast/sadiss/assets/110396146/84fc43a4-8710-410a-8f81-8a098a8a42db">


## Know issues re. Multi-Language Text-To-Speech synthesis:
We found that Samsung Android phones sometimes synthesize non-English speech with a heavy English accent. 
To remedy this you will have to change the language synthesis engine to Google's engine.
See ['Known Issues'](https://github.com/wildyeast/sadiss/wiki/Known-Issues#multi-language-text-to-speech-synthesis) to learn how to do this.
