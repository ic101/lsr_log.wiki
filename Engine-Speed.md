Eve's engine may rev to 10,000RPM

lsr_log shall support up to 21,000RPM = 350RPS. Seems reasonable to capture with a low powered embedded system.

Opto isolation interfacing to the ignition system (CDI for eve) will provide safety for the embedded system. 

<img src="http://ic101.blog/git_wiki/engine_pulse.jpg">

Signal conditioning will be tricky here as testing with a working machine is necessary to make sure the edges are clean.

The software will assume clean signal and capture the leading edges. The leading edges, and a time measurement will generate the RPM value, which will be logged with a timestamp. 

Sub 3ms may be a bit fast for simple polling. This is likely the fastest signal monitored by the system.

