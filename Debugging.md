## Run without nginx

By the default the portable service will only listen to the uwsgi protocol socket `/run/nextcloud.sock`, suitable for use with nginx.

We can change the protocol to http, by adding a drop-in to the `nextcloud.service` like this:
```
# /etc/systemd/system/nextcloud-uwsgi.service.d/override.conf
[Service]
Environment=UWSGI_PROTOCOL=http
```

We can also make the socket listen to a TCP port, by adding this drop-in to the `nextcloud-uwsgi.socket` unit:
```
# /etc/systemd/system/nextcloud-uwsgi.socket.d/override.conf
[Socket]
ListenStream=8080
```

## Attach and detach the service at --runtime:

Using the `--runtime` flag to `portablectl` makes these action non-persistent:
```
portablectl attach --now --runtime ./nextcloud.raw
systemctl cat nextcloud-uwsgi.service nextcloud-uwsgi.socket
systemctl start nextcloud-uwsgi.service
systemctl stop nextcloud-uwsgi.service
portablectl detach --now --runtime nextcloud
```

## Run a container on the image:

systemd-nspawn can start a container right from the image:
```
sudo systemd-nspawn -i ./nextcloud.raw /usr/bin/sh
```