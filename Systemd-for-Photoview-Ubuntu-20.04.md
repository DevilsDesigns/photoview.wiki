# Daemonzing Systemd for Photoview

## Systemd Setup

1. Copy the Binary over to the /usr/bin directory

`cd ~/Downloads/photoview/api/`

`sudo cp -r ./photoview /usr/bin`

2. Installing Systemd Service

`sudo nano /etc/systemd/system/photoview.service`

3. Paste below in the file we just opened to edit

```  
#!/bin/sh
[Unit]
Description=Photoview
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
WorkingDirectory=/home/demonwarrior/Downloads/photoview/api
ExecStart=/home/demonwarrior/Downloads/photoview/api/photoview
Restart=always

[Install]
WantedBy=multi-user.target

```

4. Now start the service

`sudo systemctl start photoview`

5. Check to make sure its running

`sudo systemctl status photoview`

6. If its correctly running enable it to run at startup

`sudo systemctl enabled photoview`

7. Enjoy Photoview
