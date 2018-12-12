## Polkit Support

Clightd uses polkit to ensure that only active sessions can call its methods.  
This is great security-wise; but it can be quite painful in certain situations, eg: if you lock your pc with a screen locker, your session will become inactive thus losing the ability to call Clightd.  

Some users may desire to have their screen locked and still letting clight do its magic.  
Best way to achieve it is through some [polkit](https://www.freedesktop.org/software/polkit/docs/latest/polkit.8.html) [authorization rules](https://wiki.archlinux.org/index.php/Polkit#Authorization_rules)

Here are a couple of examples:
1. Allow any user to call clightd (event inactive ones)
```
cat /etc/polkit-1/rules.d/80-clightd.rules
/* Allow any user to call clightd without authentication */
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.clightd.clightd.") == 0) {
        return polkit.Result.YES;
    }
});
```

2. For better security, you may wish to let only users inside a certain group to call clightd methods.  
Just create a "clightd" group and add your user to it:
```
sudo groupadd clightd
sudo usermod -a -G clightd $USER
```
Finally, use a rule like:
```
cat /etc/polkit-1/rules.d/80-clightd.rules
/* Allow any user belonging to "clightd" group to call clightd without authentication */
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.clightd.clightd.") == 0) {
         if (subject.isInGroup("clightd")) {
            return polkit.Result.YES;
        } else {
            return polkit.Result.NO;
        }
    }
});
```