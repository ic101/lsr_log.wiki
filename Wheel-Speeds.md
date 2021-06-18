Wheel Speeds are measured with a digital input attached to a sensor on the wheel (either hall effect or optical)

Expected rotations per second at 100mph: <br>
20.5rps

System shall support a minimum of 60rps on both wheels.<br>

Trivial for most embedded systems, and will come in on a standard GPIO pin. <br>

The GPIO will expect a pulse from the sensor. Any sensor will have to meet the speed requirements for rising and falling edges within a turn of the wheel. <br>

tr + d + tf < 16.666ms <br>

<img src="http://ic101.blog/git_wiki/wheel_pulse.jpg">

Rising edges in conjunction with the measured time will be used to determine the rps, which will be logged



