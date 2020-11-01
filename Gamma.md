Since Clightd 5.0, Gamma API exposes 3 different plugins (priority-listed below):
* Xorg
* Wl
* Drm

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