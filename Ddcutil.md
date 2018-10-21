## Ddcutil support
Clightd uses [ddcutil](https://github.com/rockowitz/ddcutil) C api to set external monitor brightness and thus supporting desktop PCs too.  

> ddcutil is a program for querying and changing monitor settings, such as brightness and color levels.  
> ddcutil uses DDC/CI to communicate with monitors implementing MCCS (Monitor Control Command Set) over I2C.  

Its support is obviously optional, as it is unfortunately not widely available (eg: ubuntu/debian do not even package ddcutil C api).  
It is being pushed though (kde plasma is going to use it: https://phabricator.kde.org/D5381).  
Users wishing to use ddcutil features, should install a modules-load.d conf file. Use:

    # make install WITH_DDC=1

On archlinux this is automatically accomplished by PKGBUILD.

**Please note that current ddcutil has issues on some screens, as noted [here](https://github.com/FedeDP/Clight/issues/35).**  
We (me and, above all, a couple of Clight users that were greatly involved in testing) worked together with ddcutil developer to fix these issues; they will be fixed in next ddcutil release.  
See [ddcutil related issue](https://github.com/rockowitz/ddcutil/issues/60).