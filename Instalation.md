## Manual steps

Unfortunately, a bit of manual intervention is needed before the nextcloud installation is successful. This can't be packed in the portable service. The portable service doesn't come with a database or nginx reverse proxy. Assuming you have a database running, nginx configured and the portable service running, you will need to:

1) first, run:
```
sudo mkdir /var/lib/nextcloud/config/
sudo touch /var/lib/nextcloud/config/CAN_INSTALL
sudo chown nextcloud:nextcloud -R /var/lib/private/nextcloud/config
```

2) and then, create a file `/var/lib/nextcloud/config/override.config.php` with:
```php
<?php
$CONFIG = array (
  'appstoreenabled' => false,
  'datadirectory' => '/var/lib/nextcloud/data',
);
```
