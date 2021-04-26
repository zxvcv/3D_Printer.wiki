In following examples:
 - in [ ] there will be name of value required(not optional) and not constant, so in command nvocation all those values must be changed for actual data according to the information provided (ex. [priority]U00 X -> 1U00 X)
 - { } means that everything inside is optional

Specification of values:
 - [priority] - allow to specify execution policy of the command (not all commands implements all policies).
    Value|Policy|Direction|Description
    :-|:-:|:-:|:-:
    0|prioritize|request|will be executed as soon as it is possible after recievie this command
    1|common|request|will be executed sequentially (when all already waiting commands will be execute)
    2|prioritize|response|message from printer with high priority
    3|common|response|common message from the printer

Passing 2 or 3 as a priority parameter in request message causes error.

***
<h3>U00 - Get motor position</h3><br/>
After this command printer will send position and position error for specified axses in format:<br/>
`3U00 [motor_identyficator] [position] [position_error]`<br/>
if more than one axis will be specified, printer will send one response per axis.

<u>Usage:</u><br/>
`1U00 {X} {Y} {Z} {E}`

<u>Example:</u><br/>
`1U00 X`<br/>
`1U00 X Z`<br/>
`1U00 X Y Z E`<br/>

***
<h3>U01 - Get motor settings</h3><br/>
After this command printer will send settings (timer frequency, step size, max speed, position zero, position end) for specified axses in format:<br/>
`3U01 [motor_identyficator] [timer_frequency] [step_size] [max_speed] [position_zero] [position_end]`<br/>
if more than one axis will be specified, printer will send one response per axis.

<u>Usage:</u><br/>
`1U01 {X} {Y} {Z} {E}`

<u>Example:</u><br/>
`1U01 X`<br/>
`1U01 X Z`<br/>
`1U01 X Y Z E`<br/>

***
<h3>U02 - Get motor flags</h3><br/>
After this command printer will send flags (isOn, reset, sleep, stepPhase, direction, reversed) for specified axses in format:<br/>
`3U02 [motor_identyficator] [isOn] [reset] [sleep] [stepPhase] [direction] [reversed]`<br/>
if more than one axis will be specified, printer will send one response per axis.

<u>Usage:</u><br/>
`1U02 {X} {Y} {Z} {E}`

<u>Example:</u><br/>
`1U02 X`<br/>
`1U02 X Z`<br/>
`1U02 X Y Z E`<br/>

***
<h3>U03 - Get GCode global settings</h3><br/>
After this command printer will send all current global settings in format:<br/>
`3U03 [speed] [angle_step] [positioning_mode] [circle_move_mode] [planeSelectionX][planeSelectionY][planeSelectionZ]`

<u>Usage:</u><br/>
`1U03`

<u>Example:</u><br/>
`1U03`<br/>

***
<h3>U10 - Absolute movement</h3><br/>
This command will linearly move specified axses to the passed coordinations.<br/>
If more than one axis will be specified, printer will calculate speed for diagonal movement.<br/>
If F (speed of the movement) parameter wont be specified, last used speed value will be used.<br/>
Axis E is not include in calculating diagonal movement (it will always move with last or passed speed).

<u>Usage:</u><br/>
`1U10 {X[value]} {Y[value]} {Z[value]} {E[value]} {F[value]}`

<u>Example:</u><br/>
`1U10 X10`<br/>
`1U10 X10 F2`<br/>
`1U10 Y15.8`<br/>
`1U10 X40.6 Y35.87 Z32.1 E21 F2.5`<br/>

<u>Known issues:</u><br/>
 - speed is implemented as one value shared with all axis (including E)

***
<h3>U11 - Relative movement</h3><br/>
This command will linearly move specified axses relatively by the passed values.<br/>
If more than one axis will be specified, printer will calculate speed for diagonal movement.<br/>
If F (speed of the movement) parameter wont be specified, last used speed value will be used.<br/>
Axis E is not include in calculating diagonal movement (it will always move with last or passed speed).

<u>Usage:</u><br/>
`1U11 {X[value]} {Y[value]} {Z[value]} {E[value]} {F[value]}`

<u>Example:</u><br/>
`1U11 X10`<br/>
`1U11 X10 F2`<br/>
`1U11 Y15.8`<br/>
`1U11 X40.6 Y35.87 Z32.1 E21 F2.5`<br/>

<u>Known issues:</u><br/>
 - speed is implemented as one value shared with all axis (including E)

***
<h3>U12 - Clockwise arc motion at feedrate</h3><br/>
This command will move specified axses clockwise arc motion by the passed values.<br/>
Axis used in command is specified by U26 command (G17, G18, G19 in GCode).<br/>
X, Y, Z parameters specify destination point of each axis (taken will be only 2 axes specified by U26). If no used (from U26) parameters will be passed, full circle will be drawn.<br/>
I, J, K parameters specify circle center relatively to start position (taken will be only 2 axes specified by U26). If no used (from U26) parameters will be passed, current it will mean take 0 instead.<br/>
If F (speed of the movement) parameter wont be specified, last used speed value will be used.<br/>
Axis E is not include in calculating arc motion movement (it will always move with last or passed speed).

<u>Usage:</u><br/>
`1U12 {X[value]} {Y[value]} {Z[value]} {E[value]} {I[value]} {J[value]} {K[value]} {F[value]}`

<u>Example:</u><br/>
`1U12 X10 Y10 I10 F5`<br/>
`1U12 I5 J5 F10`<br/>

***
<h3>U13 - Counterclockwise arc motion at feedrate</h3><br/>
This command will move specified axses counterclockwise arc motion by the passed values.<br/>
Axis used in command is specified by U26 command (G17, G18, G19 in GCode).<br/>
X, Y, Z parameters specify destination point of each axis (taken will be only 2 axes specified by U26). If no used (from U26) parameters will be passed, full circle will be drawn.<br/>
I, J, K parameters specify circle center relatively to start position (taken will be only 2 axes specified by U26). If no used (from U26) parameters will be passed, current it will mean take 0 instead.<br/>
If F (speed of the movement) parameter wont be specified, last used speed value will be used.<br/>
Axis E is not include in calculating arc motion movement (it will always move with last or passed speed).

<u>Usage:</u><br/>
`1U13 {X[value]} {Y[value]} {Z[value]} {E[value]} {I[value]} {J[value]} {K[value]} {F[value]}`

<u>Example:</u><br/>
`1U13 X10 Y10 I10 F5`<br/>
`1U13 I5 J5 F10`<br/>

***
<h3>U20 - Set axis position</h3><br/>
This command will overwrite position value of axis without any physical movement.<br/>
If more than one axis will be specified, printer will overwrite each specified axis.<br/>
WARNING: unlike commands U10 and U11 this command takes values in [mm/min]

<u>Usage:</u><br/>
`1U20 {X[value]} {Y[value]} {Z[value]} {E[value]}`

<u>Example:</u><br/>
`1U20 X1000`<br/>
`1U20 Y1500`<br/>
`1U20 X1200 Y3000 Z10000 E500`<br/>

***
<h3>U21 - Set axis position zero</h3><br/>
This command will overwrite position zero value of axis.<br/>
If more than one axis will be specified, printer will overwrite each specified axis.<br/>
WARNING: unlike commands U10 and U11 this command takes values in [mm/min]

<u>Usage:</u><br/>
`1U21 {X[value]} {Y[value]} {Z[value]} {E[value]}`

<u>Example:</u><br/>
`1U21 X1000`<br/>
`1U21 Y1500`<br/>
`1U21 X1200 Y3000 Z10000 E500`<br/>

***
<h3>U22 - Set axis position end</h3><br/>
This command will overwrite position end value of axis.<br/>
If more than one axis will be specified, printer will overwrite each specified axis.<br/>
WARNING: unlike commands U10 and U11 this command takes values in [mm/min]

<u>Usage:</u><br/>
`1U22 {X[value]} {Y[value]} {Z[value]} {E[value]}`

<u>Example:</u><br/>
`1U22 X1000`<br/>
`1U22 Y1500`<br/>
`1U22 X1200 Y3000 Z10000 E500`<br/>

***
<h3>U23 - Set axis max speed</h3><br/>
This command will overwrite max speed value of axis.<br/>
If more than one axis will be specified, printer will overwrite each specified axis.<br/>
WARNING: this command takes values in [???]

<u>Usage:</u><br/>
`1U23 {X[value]} {Y[value]} {Z[value]} {E[value]}`

<u>Example:</u><br/>
`1U23 X20`<br/>
`1U23 Y15`<br/>
`1U23 X12 Y30 Z10 E5`<br/>

***
<h3>U24 - Set axis step size</h3><br/>
This command will overwrite step size value of axis.<br/>
If more than one axis will be specified, printer will overwrite each specified axis.<br/>
WARNING: this command takes values in [???]

<u>Usage:</u><br/>
`1U24 {X[value]} {Y[value]} {Z[value]} {E[value]}`

<u>Example:</u><br/>
`1U24 X200`<br/>
`1U24 Y150`<br/>
`1U24 X102 Y300 Z100 E50`<br/>

***
<h3>U25 - Set motor reversed flag</h3><br/>
This command will overwrite reversed flag of the specific motor.<br/>
If more than one axis will be specified, printer will overwrite each specified axis.<br/>
All values except 0 will be treated as 1.

<u>Usage:</u><br/>
`1U25 {X[value]} {Y[value]} {Z[value]} {E[value]}`

<u>Example:</u><br/>
`1U25 X0`<br/>
`1U25 Y1`<br/>
`1U25 X0 Y1 Z1 E1`<br/>

***
<h3>U26 - Plane Selection (for circular milling operations)</h3><br/>
This command will set plane for circular move operations.<br/>
X, Y, Z parameters could be passed, but only 2 of 3, if command will contain more of less than 2 parameters error will be thrown

<u>Usage:</u><br/>
`1U26 {X} {Y} {Z}`

<u>Example:</u><br/>
`1U26 X Y`<br/>
`1U26 X Z`<br/>
`1U26 Y Z`<br/>

***
<h3>U27 - Set angle step (for circular milling operations)</h3><br/>
This command will set angle step for circular move operations.<br/>
Passed value must be between _ANGLE_MIN_VAL (0.01 dgr) and _ANGLE_MAX_VAL (45. dgr)<br/>
WARNING: this value wont be saved after turn off the power (default is 1. dgr)!

<u>Usage:</u><br/>
`1U27 {V[value]}`

<u>Example:</u><br/>
`1U27 {V10}`<br/>
`1U27 {V1.5}`<br/>

***
<h3>U40 - Start SD card program</h3><br/>
This command will start to executing GCode program form SD card in file 'FL.txt'.

<u>Usage:</u><br/>
`[priority]U24 {X[value]} {Y[value]} {Z[value]} {E[value]}`

<u>Example:</u><br/>
`1U40`<br/>

<u>Known issues:</u><br/>
 - it is not possible right now to break started program