## Ddcutil support
Clightd uses [ddcutil](https://github.com/rockowitz/ddcutil) C api to set external monitor brightness and thus supporting desktop PCs too.  

> ddcutil is a program for querying and changing monitor settings, such as brightness and color levels.  
> ddcutil uses DDC/CI to communicate with monitors implementing MCCS (Monitor Control Command Set) over I2C.  

Its support is obviously optional, as it is unfortunately not widely available (eg: ubuntu/debian do not even package ddcutil C api).  
It is being pushed though (kde plasma is going to use it: https://phabricator.kde.org/D5381).  