# Command with 1 Parameter
|Command|Description|Parameter|Example|
|----|------------|----------|----------|
|SLEEP<br>WAIT|Wait some time before parsing next command| time in millisecond|`${SLEEP 500}`|
|CAPS<br>CAPSLOCK|Switch Caps Lock Status| `0` to disable and `1` to enable|`${CAPS 1}`|
|NUM<br>NUMLOCK|Switch Num Lock Status| `0` to disable and `1` to enable|`${NUM 1}`|
|SCROLLLOCK|Switch Scroll Lock Status| `0` to disable and `1` to enable|`${SCROLLLOCK 1}`|

# Command with 2 Parameters

|Command|Description|Parameter 1|Parameter 2|Example|
|----|------------|----------|----------|--------------|
|MOUSEMOVE| Move mouse cursor to location from parameters | x value, distance to the left side of screen, in px|y value, distance to the top side of screen, in px|`${MOUSEMOVE 800 600}`|
|CLICK<br>LCLICK<br>LEFTCLICK | Move mouse cursor to location from parameters and simulate a left click | same as above |same as above|`${CLICK 800 600}`|
|RCLICK<br>RIGHTCLICK | Move mouse cursor to location from parameters and simulate a right click | same as above |same as above|`${RCLICK 800 600}`|
|MCLICK<br>MIDDLECLICK | Move mouse cursor to location from parameters and simulate a middle click (meaning clicking the scroll wheel) | same as above |same as above|`${MCLICK 800 600}`|

Note: You may get the (x,y) values using [sendmouse](https://github.com/myfreeer/sendmouse) tool