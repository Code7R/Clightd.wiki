Clightd offers a bus interface at org.clightd.clightd that is splitted into various objects paths/interfaces.

## /org/clightd/clightd

### Properties

| Prop | OUT | OUT values | Writable | Const |
|-|:-:|-|:-:|-|
| Version | s | <ul><li>Clightd version</li></ul> | | ✔ |

## /org/clightd/clightd/Backlight

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | X only |
|-|:-:|-|:-:|-|:-:|-|
| GetAll | s | <ul><li>Backlight interface for internal monitor (*Nullable*)</li></ul> | a(sd) | <ul><li>Array of struct with serialNumber and current backlight pct for each screen</li></ul> | | |
| SetAll | d(bdu)s | <ul><li>Target pct</li><li>Backlight Smooth struct</li><li>Internal laptop's screen interface (*Nullable*)</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | |
| RaiseAll | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Internal laptop's screen interface (*Nullable*)</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | |
| LowerAll | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Internal laptop's screen interface (*Nullable*)</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | |
| Get | s | <ul><li>Backlight serial</li></ul> | sd | <ul><li>Struct with serialNumber and current backlight pct for desired screen</li></ul> | | |
| Set | d(bdu)s | <ul><li>Target pct</li><li>Backlight Smooth struct</li><li>Desired backlight serial</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | |
| Raise | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Desired backlight serial</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | |
| Lower | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Desired backlight serial</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | |

**Note that passing an empty/NULL string as internal backlight interface parameter will make clightd use first subsystem matching device it finds (through libudev) for SetAll/GetAll/RaiseAll/LowerAll methods!**

**Note that Set/Get/Lower/Raise methods require an existent serial to be passed as parameter. You cannot pass a NULL/empty string even for internal laptop backlight.**

**Note that {Set/Raise/Lower}All will fail with EEXIST if another {Set/Raise/Lower}All call is already running. Set/Raise/Lower will fail if desired serial is already being changed by some other clients.**

*Backlight Smooth struct*:  
* b -> isSmooth (true for smooth change)
* d -> smooth step (eg: 0.02)
* u -> smooth timeout: timeout for smoothing in ms

## /org/clightd/clightd/Gamma

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | X only |
|-|:-:|-|:-:|-|:-:|-|
| Get | ss | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li></ul> | i | <ul><li>Current display gamma temp</li></ul> | | ✔ |
| Set | ssi(buu) | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li><li>New gamma value</li><li>Gamma Smooth struct</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ |

*Gamma Smooth struct*:  
* b -> isSmooth (true for smooth change)
* u -> smooth step (eg: 50)
* u -> smooth timeout: timeout for smoothing in ms

## /org/clightd/clightd/Sensor

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | X only |
|-|:-:|-|:-:|-|:-:|-|
| Capture | si | <ul><li>Sensor sysname(eg: Video0 for webcam) (*Nullable*)</li><li>Number of frames to be captured</li></ul> | sad | <ul><li>Sensor sysname captured</li><li>Array of frames' brightness in pct</li></ul> | ✔ | |
| IsAvailable | s | <ul><li>Sensor sysname(eg: Video0) to be checked. (*Nullable*)</li></ul> | sb | <ul><li>Sensor sysname found</li><li>True if any sensor could be found</li></ul> | | |

**Note that passing an empty/NULL string as device sysname will make clightd use first sensor device it finds (through libudev).**  

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | ss | <ul><li>Sensor's devpath</li><li>Action string, as received from udev. Eg: "add", "remove"</li></ul> |

Supported sensors, by priority:
* ALS devices
* Camera devices

For each supported device type, a new object path that implements same interface as /org/clightd/clightd/Sensor will be created to forcefully use that device's type. So these objects' paths are available too:
* /org/clightd/clightd/Sensor/Als
* /org/clightd/clightd/Sensor/Camera  

*When a new sensor becomes available, a "Changed" signal is sent on both /org/clightd/clightd/Sensor and /org/clightd/clightd/Sensor/$SensorType object paths*.

## /org/clightd/clightd/Dpms

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | X only |
|-|:-:|-|:-:|-|:-:|-|
| Get | ss | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li></ul> | i | <ul><li>Current dpms state</li></ul> | |✔|
| Set | ssi | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li><li>New dpms state</li></ul> | i | <ul><li>New setted dpms state</li></ul> | ✔ | ✔ |
| GetTimeouts | ss | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li></ul> | iii | <ul><li>Dpms timeouts values</li></lu> |  | ✔ |
| SetTimeouts | ssiii | <ul><li>env DISPLAY</li><li>env XAUTHORITY</li><li>New dpms timeouts</li></ul> | iii | <ul><li>New dpms timeouts</li></ul> | ✔ | ✔ |

## /org/clightd/clightd/Idle

Idle interface is "client" based: you request a new Idle client, set required Client's properties, and then start it. 
When you are finished, you can stop it and destroy it.  
Note that caller is validated against desired client, ie: if you created Client0, you can only call methods and set properties on Client0. If you try on Client1, you will receive EPERM error.  
Please also note that while no methods is explicitly X-only, for now internally Idle still uses xlib to gather information about Clients's idle times, thus this API still only works on X.  
The good news is that new API has been written with wlroots Idle protocol in mind, thus it will be simple to port it on wlroots.

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | X only |
|-|:-:|-|:-:|-|:-:|-|
| GetClient | | | o | <ul><li>New Idle client's object path</li></ul> | | |
| DestroyClient | o | <ul><li>Client's to be destroyed</li></ul> | | | | |

## /org/clightd/clightd/Idle/ClientX

### Properties

| Prop | OUT | OUT values | Writable | Const |
|-|:-:|-|:-:|-|
| Display | s | <ul><li>Client's display</li></ul> | ✔ | |
| AuthCookie | s | <ul><li>Client AuthCookie (Xauthority path on X)</li></ul> | ✔ | |
| Timeout | u | <ul><li>Client's timeout in seconds</li></ul> | ✔ | |

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | X only |
|-|:-:|-|:-:|-|:-:|-|
| Start | | | | | | |
| Stop | | | | | | |

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Idle | b | <ul><li>New idle value for Client</li></ul> |