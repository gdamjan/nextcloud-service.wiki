# FAQ

### I'm getting a pcre jit error 
```
preg_match(): Allocation of JIT memory failed, PCRE JIT will be disabled. This is likely caused by security restrictions. Either grant PHP permission to allocate executable memory, or set pcre.jit=0
```

Portable service in systemd have automatically enabled [`MemoryDenyWriteExecute=yes`](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#MemoryDenyWriteExecute=) which prohibits memory mappings that are both writable and executable. This stops PCRE JIT (or any JIT) from working. Run `systemctl edit nextcloud.service` and add the following drop-in:
```
[Service]
MemoryDenyWriteExecute=no
```

### Are static files served by nginx

No. Since the host and the portable service live in different namespaces, nginx can't see the static files. Luckily, uwsgi has a good enough static file server, that works just as well.