## Build time switches:
* ENABLE_GAMMA=1 (to enable gamma support)
* ENABLE_DPMS=1 (to enable dpms support)
* ENABLE_IDLE=1 (to enable user idle time support)
* ENABLE_DDC=1 (to enable [ddcutil](https://github.com/FedeDP/Clightd/wiki/Ddcutil) support)

## Build instructions:
To build clightd, after installing proper dependencies, you just need to issue a:

    $ mkdir build
    $ cd build
    $ cmake -DENABLE_DDC=1 -DENABLE_GAMMA=1 -DENABLE_IDLE=1 -DENABLE_DPMS=1 ../
    $ make

Eventually, to install it:

    # make install

**It is fully valgrind and cppcheck clean.**

### Valgrind is run with:

    $ alias valgrind='valgrind --tool=memcheck --leak-check=full --track-origins=yes --show-leak-kinds=all -v'

### Cppcheck is run with:

    $  cppcheck --enable=style --enable=performance --enable=unusedFunction