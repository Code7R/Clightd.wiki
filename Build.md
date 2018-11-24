## Build time switches:
* DISABLE_GAMMA=1 (to disable gamma support)
* DISABLE_DPMS=1 (to disable dpms support)
* DISABLE_IDLE=1 (to disable user idle time support)
* DISABLE_DDC=1 (to disable [ddcutil](https://github.com/FedeDP/Clightd/wiki/Ddcutil) support)

## Build instructions:
To build clightd, after installing proper dependencies, you just need to issue a:

    $ mkdir build
    $ cd build
    $ cmake ../
    $ make

Eventually, to install it:

    # make install

**It is fully valgrind and cppcheck clean.**

### Valgrind is run with:

    $ alias valgrind='valgrind --tool=memcheck --leak-check=full --track-origins=yes --show-leak-kinds=all -v'

### Cppcheck is run with:

    $  cppcheck --enable=style --enable=performance --enable=unusedFunction