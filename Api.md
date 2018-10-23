**Note that passing an empty/NULL string as internal backlight interface parameter will make clightd use first subsystem matching device it finds (through libudev).** It should be good to go in most cases.

## Methods

*Smooth struct* here means:  
* b -> isSmooth (true for smooth change)
* d (u for gamma) -> smooth step (eg: 0.02 for brightness, or 50 for gamma)
* u -> smooth timeout: timeout for smoothing

| Method | IN | IN values | OUT | OUT values | Polkit restricted | X only |
|-|:-:|-|:-:|-|:-:|-|
| GetBrightness | s | <ul><li>Backlight interface for internal monitor</li></ul> | a(sd) | Array of struct with serialNumber and current backlight pct for each screen | | |
| SetBrightness | d(bdu)s | <ul><li>Target pct</li><li>Smooth struct</li><li>Internal laptop's screen interface</li></ul> | b | True if no error happens | ✔ | |
| GetGamma | ss | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li></ul> | i | Current display gamma temp | | ✔ |
| SetGamma | ssi(buu) | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li><li>New gamma value</li><li>Smooth struct</li></ul> | b | True if no error happens | ✔ | ✔ |
| CaptureWebcam | si | <ul><li>Webcam sysname(eg: Video0)</li><li>Number of frames to be captured</li></ul> | sad | <ul><li>Webcam sysname captured</li><li>Array of frames' brightness in pct</li></ul> | ✔ | |
| IsWebcamAvailable | s | <ul><li>Webcam sysname(eg: Video0) to be checked. NULL or Empty to check if any Webcam is available.</li></ul> | sb | <ul><li>Webcam sysname found</li><li>True if any webcam could be found</li></ul> | | |
| CaptureAls | si | <ul><li>Als sysname</li>Number of captures</ul> | sad |  <ul><li>Als sysname captured</li><li>Array of ambient brightness in pct</li></ul> | ✔ | |
| IsAlsAvailable | s | <ul><li>Als sysname to be checked. NULL or Empty to check if any Als device is available</li></ul> | sb |  <ul><li>Als sysname found</li><li>True if any als sensor could be found</li></ul> | | |
| CaptureSensor | si | <ul><li>Supported sensor sysname</li>Number of captures</ul> | sad |  <ul><li>Sensor captured</li><li>Array of ambient brightness in pct</li></ul> | ✔ | |
| IsSensorAvailable | s | <ul><li>Supported sensor sysname to be checked. NULL or Empty to check if any Sensor is available.</li></ul> | sb |  <ul><li>Sensor found</li><li>True if any supported sensor could be found</li></ul> | | |
| GetDpms | ss | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li></ul> | i | Current dpms state | |✔|
| SetDpms | ssi | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li><li>New dpms state</li></ul> | i | New setted dpms state | ✔ | ✔ |
| GetDpmsTimeouts | ss | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li></ul> | iii | Dpms timeouts values |  | ✔ |
| SetDpmsTimeouts | ssiii | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li><li>New dpms timeouts</li></ul> | iii | New dpms timeouts | ✔ | ✔ |
| GetIdleTime | ss | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li></ul> | i | Current idle time in ms | | ✔ |

## Properties

| Prop | OUT | OUT values |
|-|:-:|-|
| Version | s | <ul><li>Clightd version</li></ul> |

## Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| WebcamChanged | ss | <ul><li>Webcam's devpath</li><li>Action string, as received from udev. Eg: "add", "remove"</li></ul> |
| AlsChanged | ss | <ul><li>Als' devpath</li><li>Action string, as received from udev. Eg: "add", "remove"</li></ul> |
| SensorChanged | ss | <ul><li>Sensor's (webcam or als) devpath</li><li>Action string, as received from udev. Eg: "add", "remove"</li></ul> |
