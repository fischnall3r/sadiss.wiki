Expert mode is a (somewhat experimental) option to decrease timing variations in-between individual phones running SADISS clients.

The problem:
Smartphones, depending on their age, quality, etc. come with very different audio latencies. (we measured differences of up to 350 ms(!))

Since we did not find a reliable way of automatically detecting these differences in latencies, we opted for a manual way of compensation for them.

We only recommend the use of expert mode for highly controlled situations like smallish ensembles or choirs, that depend on tight timing and do have structured rehearsal time.

Include the option of 'Expert mode' during the creation of the QR-code(s) by setting the option during the creation dialogue.
Scanning this QR-Codes, the SADISS client will display the following screen:

![Client_ExpertMode](https://github.com/wildyeast/sadiss/assets/110396146/3e750d64-5d32-443c-a2d0-9f87798ad79e)

<img width="400" alt="Expert Mode Screen" src="https://github.com/wildyeast/sadiss/assets/110396146/3e750d64-5d32-443c-a2d0-9f87798ad79e">

You will have to start/loop a clicking track from the SADISS server to manually synchronise the different client.

In expert mode, the different phones are manually synchronised to each other by simply adjusting each client's delay from 'system time'.

For this simply choose the smartphone you think might have the lowest latency (usually the most expensive and newest on) and use it as you reference metro.