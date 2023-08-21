Expert mode is a (somewhat experimental) option to decrease timing variations in-between individual phones running SADISS clients.

The problem:
Smartphones, depending on their age, quality, etc. come with very different audio latencies. (we measured differences of up to 350 ms(!))

Since we did not find a reliable way of automatically detecting device latencies, we opted for a manual way of compensation for them.

We only recommend the use of expert mode for highly controlled situations like smallish ensembles or choirs, that depend on tight timing and do have structured rehearsal time.

## How to set up a performance using Expert mode:
Information contained in the performance's QR-Codes determines if Clients scanning these go into 'expert mode' or not. Hence you need to include the option of 'Expert mode' during the creation of the QR-code(s) by ticking the box during the creation dialogue.

Scanning this QR-Codes, the SADISS client will display the following screen:

<img width="400" alt="Expert Mode Screen" src="https://github.com/wildyeast/sadiss/assets/110396146/3e750d64-5d32-443c-a2d0-9f87798ad79e">

You will have to loop a click track from the SADISS server to provide a signal to manually synchronise the different clients with. The individual phones are manually synchronised to each other by simply adjusting each client's delay from 'system time'.

For this simply choose **ONE** smartphone you think might have the lowest latency (usually the most expensive and newest on) and use it as you reference metro to synchronise all others to.

The client apps will remember the setting.