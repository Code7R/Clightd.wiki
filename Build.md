## Build time switches:
* ENABLE_GAMMA=1 (to enable gamma support)
* ENABLE_DPMS=1 (to enable dpms support)
* ENABLE_DDC=1 (to enable [ddcutil](https://github.com/FedeDP/Clightd/wiki/Ddcutil) support)
* ENABLE_SCREEN=1 (to enable screen emitted backlight computation support, X only)

## Build instructions:

Install needed dependencies;  
On Ubuntu:

    $ sudo apt install build-essential cmake libsystemd-dev libxrandr-dev libxext6-dev

On Fedora:

    $ sudo dnf install @development-tools cmake systemd-devel libXrandr-devel libXext-devel

Plus, you have to manually install [libmodule](https://github.com/FedeDP/libmodule) and [ddcutil](https://github.com/rockowitz/ddcutil) from sources.

Then, to build clightd, you just need to issue a:

    $ mkdir build
    $ cd build
    $ cmake \
        -G "Unix Makefiles" \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_INSTALL_LIBDIR=lib \
        -DCMAKE_BUILD_TYPE="Release" \
        -DENABLE_DDC=1 -DENABLE_GAMMA=1 -DENABLE_DPMS=1 -DENABLE_SCREEN=1 \
        ..
    $ make

Installation - Generic OS
-------------------------

    # make install

Installation - Red Hat
----------------------

    $ cpack -G RPM

And finally install generated RPM package.

Installation - Debian
---------------------

    $ cpack -G DEB

And finally install generated DEB package.

**It is fully valgrind and cppcheck clean.**

### Valgrind is run with:

    $ alias valgrind='valgrind --tool=memcheck --leak-check=full --track-origins=yes --show-leak-kinds=all -v'

### Cppcheck is run with:

    $  cppcheck --enable=style --enable=performance --enable=unusedFunction