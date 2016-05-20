Now that we're official distributors of Simplify 3D Software, some users have found some problems when connecting the printer to Simplify's control panel. 

The error is that the printer first connects but then a **CRC** error occur and the printer starts rebooting itself endlessly. 
Something like this: 

```
Attempting connection at \\.\COM4...
RECEIVED: 01-1.1.4
RECEIVED: echo:start
RECEIVED: BCN3D Sigma
  Testing plaintext communication protocol...
  Testing binary communication protocol...
  Testing alternate communication protocols...
RECEIVED: echo:Stored settings retrieved
  Attempting RTS reset and trying again...
RECEIVED: ok
  Connected to machine!
SENT: T0
WARNING: CRC mismatch detected
RECEIVED: 
RECEIVED: echo:Active Extruder: 0
Active Extruder: 0
RECEIVED: ok
SENT: M105
RECEIVED: ok T:17.7 /0.0 B:18.6 /0.0 T0:17.7 /0.0 T1:19.0 /0.0 @:0 B@:0
  Connection failed.
```

We've found that you need to configure the menu under `tools > Firmware Configuration > Communication` and set the options like in the following screen capture:

![Simplify's config menu](https://github.com/BCN3D/BCN3D-Cura-Windows/blob/master/img/simplify%20options.jpg)


Be aware of disabling "allow command buffering". Then you can connect to the printer normally. 

>Remember to set the **Baudrate** to 250000!