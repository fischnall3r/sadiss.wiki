SADISS stands for _socially aggregated, digitally integrated sound system_.

It  is a web-based application that bundles smartphones into monumental yet intricate sound systems or choirs/ensembles. It is developed at [Institute for Composition, Conducting & Computer music](https://www.bruckneruni.at/en/institutes/composition-conducting-and-computer-music) of the Anton Bruckner University (Linz, Austria). The project's homepage you can find here: [sadiss.net](https://sadiss.net)

Following a client-server model, the SADISS server distributes information about sounds or text to be synthesized to the smartphones/clients currently registered, which in turn synthesize sound or speech accordingly. Clients connect to the server via the Internet, they do not have to be on the same WiFi, Subnet, etc.


Structure of SADISS' architecture:
<img width="800" alt="Overview_StructureSadiss" src="https://github.com/wildyeast/sadiss/assets/110396146/727af865-1ed5-4be2-9b2c-5bffd05094ee">


There are two basic ways of working with SADISS, one we refer to the as **Sound System**, the other one as the **Choir** mode:

## The Sound System:

Example:
For a concert/performance 100 people show up in the audience. Using the SADISS client app on their phones these scan ONE single QR code displayed at the entrance to the venue  to register their phones with the SADISS server which uses the 100 smartphones as individual, synchronised synthesizers creating a massively multichannel, immersive sea of sound.

Using Text-To-Speech synthesis, SADISS can also synthesize on (potentially multi-lingual) stream of speech.

Structure of SADISS in sound system mode:
<img width="800" alt="SoundSystem_structure" align="center" src="https://github.com/wildyeast/sadiss/assets/110396146/4465e867-9b6b-4a5c-891e-25b334333776">


## The Choir:

Example:
40 people show up to a performance. Using the SADISS app on their phones, they register via 4 different QR-codes. With 10 audience members having scanned each one of the 4 QR-codes, we have just created four sub-groups (or voices) of 10 members each. 

Using headphones, the audience turned (co-)performers listen to pitches to sing/hum and (via text-to-speech synthesis) spoken instructions to follow. This potentially enables us to have the group of people sing 4-part harmonies and/or perform different actions while doing so.

In 'choir' mode for each SADISS voice an individual QR code is created:

<img width="400" alt="Choir_QR-phones" align="center" src="https://github.com/wildyeast/sadiss/assets/110396146/fd518b48-57f4-45c9-a19e-624a8360d84f">

‘choir’ mode establishes stable relationships between partial & TTS voice and individual client (determined by QR scanned):

<img width="400" alt="Choir_partials-phones" align="center" src="https://github.com/wildyeast/sadiss/assets/110396146/fb630d10-92ba-4ef7-a835-23580ca84628">


While SADISS builds on one central approach, that is bundling of smartphones into orchestras by distributing different partials and text-to-speech items to be synthesized, quite a lot of different use cases ranging from music to theatre and public intervention can be imagined.


### FAIR WARNING
It is important to understand that the SADISS server does not distribute audio-files but rather information about what frequencies and text snippets the individual client apps registered shall synthesize on the smartphones they are running on.

For Text-To-Speech synthesis this means that we have NO control over the actual sound of the computer voice (male, female, accent, etc.).
For audio synthesis this means we DO NOT KNOW the volume of each phone's contribution to the overall sound of the re-synthesized spectrum, nor can we know how its' speakers actually sound (some of them sound pretty rough). Also, difference in latency might be astonishing.

Hence, we strongly advise novice users of SADISS NOT TO WORRY too much about phase correlation and other such minute details, but to embrace the chaotic wonders a group of people holding phones in physical space might discover.