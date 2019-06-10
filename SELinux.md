## SELinux integration

A Clight user, [@tminor](https://github.com/tminor), spent some time fixing Clightd integration with SELinux,  
and finally offered its contribution: a SELinux type enforcement file:  
```
module clightd 1.0;

require {
        type init_t;
        type xserver_t;
        type xauth_home_t;
        type v4l_device_t;
        class chr_file { ioctl map open read write };
        class unix_stream_socket connectto;
        class file { getattr open read };
}

#============= init_t ==============

allow init_t v4l_device_t:chr_file { ioctl map open read write };
allow init_t xauth_home_t:file getattr;

allow init_t xauth_home_t:file { open read };

allow init_t xserver_t:unix_stream_socket connectto;
```

Thanks for this contribution and happy tweaking!