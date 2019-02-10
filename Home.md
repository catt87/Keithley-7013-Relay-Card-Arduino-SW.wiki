Welcome to the Keithley-7013-Relay-Card-Arduino-SW wiki!

Control is done by sendig the following format to the Arduino:

[Channel_Name]=[State]{;}

Where:
[Channel_Name] can be any (integer) number fron 1 to 20
[State] is "ON" or "OFF"
After the state there must be an obligatory ";"

Example:

1=ON;   -> Turning Channel 1 On
14=OFF;   -> Turning Channel 14 Off


Also, multiple commands can be issues at the same time. For example:

2=ON;3=OFF;4=ON;

NOTE: After every command, a CR LF is needed

Take note that the code is not properly developed and awkward. I have provided comments for some stuff so you can understand what's actually going on.

Also, you can visit this page for more info and build history:
https://electronicsplayground.blogspot.com/2019/02/keithley-7013-c-relay-card-headless.html

