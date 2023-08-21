It is helpful to think of SADISS tracks as the equivalent of **scores** for orchestral or choir compositions or the **script** to a given play. This is why every track needs to be fully prepared beforehand. Please refer to the 'Preparing data for SADISS tracks' section of our Wiki's menu for detailed instructions on how prepare your data.

SADISS **tracks** are organised in **performances**, they can be started, stopped and looped from within the performance interface.

SADISS tracks and performances have the option to work in **multi-lingual** ways, potentially giving audience members the choice between different languages for a performance's Text-To-Speech content.

## Tracks
SADISS track be set to work as Sound System tracks (default) or as Choirs. 

### Sound System Mode
In sound system mode all registered clients are interpreted as equal members of one big synthesizer orchestra, working together to synthesize one score. The server's basic task is to dynamically distribute all partials to be synthesised to clients registered. This means that each registered client synthesises and individual parts of the overall score thus contributing to the spatial sea of sound.

In Sound System mode there is only ONE single Text-To-Speech stream (uploaded to the track in .SRT format), which is synthesised by all registered clients in synchronicity. Given that each client might use a different voice to 'speak', there will be variations in timing and sound between the individual phones. In Sound System mode multi-language capabilities are still available.

### Choir Mode
In choir mode stable relations between a specific voice and the client app are established.

A helpful way to think of it might be: 

Instead of scanning the QR-codes for the play 'Romeo & Juliet' you scan the code for 'Juliet', which in turn makes your phone only speak Juliet's lines, beautifully in sync with the lines spoken by your neighbour's phone, which was used to scan the 'Romeo' QR-Code.

Given that SADISS can to this trick not only for two speaking roles, but for many more, to which it can also deliver audio cues via partial synthesis, it becomes clear that it opens up quite some space for theatrical and musical experimentation. Also, keep in mind, that Juliet might have chosen 'Greek' as her language, while Romeo chose 'Spanish'.

## Performances
A SADISS Performance is a collection of SADISS track. From within a performance these tracks can be started, looped and stopped by the user.

Speaking in a very rough way, the server runs a performance in the following way:

Every 1 second it distributes data on the partials to be distributed to all currently registered clients. The maximum number of partials synthesized by one client at a time is 16. The data for each partial consists of frequency/amplitude values for every 10ms.

TTS-data (basically short sequences of text) is distributed in similar manner. Once a text sequence is received by a client app it immediately start synthesising it. This means that the time resolution for TTS sequences to start currently is 1 second.

### QR-Codes
QR-Codes establish the link between client and performance, or to be more precise; between client app and its role within a specific SADISS performance. More on [creating QR Codes](https://github.com/wildyeast/sadiss/wiki/Creating-QR-Codes).
