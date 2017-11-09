
Group   9:   Erik,   Dawit,   Dai,   Surya ECE   411   -   HW   5 11/8/2017

Module
Finite   State   Machine
Inputs
Button:   Button   push   overrides   automatic   temperature   control A/D   1:   Converted   Potentiometer   signal
A/D   2:   Converted   Temperature   signal
Outputs
Fan:   Turns   on   fan   that   blows   air   into   enclosure Heater:   Turns   on   heating   pad
Functionality
The   FSM   has   the   following   states:   (1)Fan   and   Heater   on   in   Automatic Mode;   (2)   Fan   and   Heater   on   in   user   mode;   (3)   Fan   and   Heater   off.   You enter   state   one   by   inputting   a   temperature   below   65   degrees   and   you   stay there   until   the   button   is   pushed   or   the   temperature   increases   above   75 degrees.   You   enter   state   two   by   pressing   the   user   button   and   you   stay there   until   you   reach   the   temperature   determined   by   the   user   with   the potentiometer   input   or   the   button   is   pushed   again.      You   enter   state   three when   the   threshold   temperature   from   the   previous   state   has   been reached.

Module
A/D   Converter
Inputs
Button:   Button   indicates   A/D   to   toggle   out   signal   to   LCD   from potentiometer   or   temperature   sensor
Temperature   sensor:   Analog   signal   indicating   current   temperature Potentiometer:   Analog   signal   used   if   system   enters   user   mode
Outputs
A/D1:Outputs   potentiometer   signal
A/D2:   Outputs   temperature   signal
LCD:Displays   potentiometer   signal   in   user   mode   and   ambient   temperature in   automatic   mode
Functionality
Converts   two   analog   signals.      One   from   the   potentiometer   and   one   from   a temperature   sensor.      The   converted   signals   are   always   output   to   the   FSM but   the   output   to   the   LCD   is   determined   by   the   button   signal.      The   button toggles   between   the   potentiometer   and   the   temperature   sensor.