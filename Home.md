# FAQ

### Running OCC

Unfortunately running OCC is not straight forward, since the service is running in its own RootImage. The full command needs to specify the same directives as the service, or at least the following:

```
systemd-run --pty --wait --collect --quiet \
            --uid nextcloud -p DynamicUser=yes \
            --service-type=exec \
            -p StateDirectory=nextcloud \
            -p LogsDirectory=nextcloud \
            -p TemporaryFileSystem=/var \
            -p RootImage=/var/lib/portables/nextcloud_27.1.4.raw \
            /bin/occ
```

> make sure to specify the correct image file

### I'm getting a pcre jit error 
```
preg_match(): Allocation of JIT memory failed, PCRE JIT will be disabled. This is likely caused by security restrictions. Either grant PHP permission to allocate executable memory, or set pcre.jit=0
```

Portable service in systemd have automatically enabled [`MemoryDenyWriteExecute=yes`](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#MemoryDenyWriteExecute=) which prohibits memory mappings that are both writable and executable. This stops PCRE JIT (or any JIT) from working. Run `systemctl edit nextcloud.service` and add the following drop-in:
```
[Service]
MemoryDenyWriteExecute=no
```

### Get php info

If you wanna check the PHP configuration, you can invoke `php -i` like this:
```
systemd-run --pty --wait --collect --quiet \
       --uid nextcloud -p DynamicUser=yes \
       --service-type=exec \
       -p StateDirectory=nextcloud \
       -p TemporaryFileSystem=/var \
       -p RootImage=/var/lib/portables/nextcloud_<VERSION>.raw \
       /bin/php -i
```

### Are static files served by nginx

No. Since the host and the portable service live in different namespaces, nginx can't see the static files. Luckily, uwsgi has a good enough static file server, that works just as well.

### What host OSs are supported

Any Linux distribution that has systemd later than 240 should work. Kernel would need squashfs support. I've tested on:

* Ubuntu 20.04 and later should work
* Debian 11
* ArchLinux