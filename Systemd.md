The example below means creating new system user `freedit` with its home directory:

``` bash
sudo useradd -m freedit
```

After that, create new service:

``` bash
sudo nano /etc/systemd/system/freedit.service
```

Add following lines:

``` /etc/systemd/system/freedit.service
#/etc/systemd/system/freedit.service
[Unit]
After=network.target
Wants=network.target

[Service]
Type=simple

User=freedit
Group=freedit

SyslogIdentifier=freedit
WorkingDirectory=/home/freedit

ExecStart=/usr/local/bin/freedit
ExecReload=/bin/kill -HUP $MAINPID

StandardOutput=file:///home/freedit/debug.log
StandardError=file:///home/freedit/error.log

Restart=on-failure
RestartSec=900

[Install]
WantedBy=multi-user.target
```
* save & exit (e.g. `ctrl+x` & `Y`)
* `sudo systemctl restart freedit` - run the server
* `sudo systemctl enable freedit` - launch on startup
* `sudo systemctl status freedit` - check status