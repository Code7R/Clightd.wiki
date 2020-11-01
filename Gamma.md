Since Clightd 5.0, Gamma API exposes 3 different plugins (priority-listed below):
* /org/clightd/clightd/Gamma/Xorg
* /org/clightd/clightd/Gamma/Wl
* /org/clightd/clightd/Gamma/Drm

When calling any of those, their plugin will be used; when calling main object path first available plugin will be used instead given the above priority-listed list. 

Note that `Changed` signal will be sent on both main object path and used plugin's path.

The API is the same for any of those plugins; but first 2 input parameters ("ss") meaning changes:

### Xorg

* $DISPLAY
* $XAUTHORITY

### Wl

* $WAYLAND_DISPLAY
* $XDG_RUNTIME_DIR

_On Wayland, Gamma smooth transitions are not supported._  
**Support on wayland requires the compositor to implement `wlr-gamma-control-unstable-v1` protocol.**

### Drm

* card number (found through `ls /dev/dri/card*`)
* unused

_When first param is left empty, clightd will fallback to "0", making it try to use /dev/dri/card0._