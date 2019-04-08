Debian/Ubuntu alapú rendszereken, ahol már van systemctl:

Lépj root módba:

`su`

vagy

`sudo su`

`cd digionline`

`nano digionline.sh`

**Ide illeszd be:**

`#!/bin/bash`

`PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`

`cd <telepítéshelye>/digionline`

`npm start`

CTRL+X, CTRL+Y, ENTER

`nano digionline.service`

**Másold be:**

`[Unit]`

`Description=digionline servlet app`

`[Service]`

`ExecStart=<telepítéshelye>/digionline.sh`

`Restart=always`

`User=root`

`Group=root`

`Environment=PATH=/usr/bin:/usr/local/bin`

`Environment=NODE_ENV=production`

`WorkingDirectory=<telepítéshelye>/digionline`


`[Install]`

`WantedBy=multi-user.target`

CTRL+X, CTRL+Y, ENTER

`cp digionline.service /etc/systemd/system`

`systemctl start digionline`

`systemctl enable digionline`

Kérdés, észrevétel itt Github-on vagy Telegram csoportunkban: https://t.me/szabbenjamin_digionline

