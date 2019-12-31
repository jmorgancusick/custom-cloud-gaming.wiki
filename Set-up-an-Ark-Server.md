Install Prereqs
~~~
sudo apt-get install lib32gcc1
~~~

Enable 32 bit architecture
~~~
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install steamcmd
~~~

Otherwise follow: https://www.linode.com/docs/game-servers/create-an-ark-survival-evolved-server-on-ubuntu-16-04/


Error: 

~~~
Failed to start ark.service: Unit ark.service is not loaded properly: Exec forma           t error.
See system logs and 'systemctl status ark.service' for details.
~~~

Solution:

* Set correct paths for ExecStartPre, ExecStart and ExecStop in ```/lib/systemd/system/ark.service```

~~~
[Unit]
Description=ARK Survival Evolved
[Service]
Type=simple
Restart=on-failure
RestartSec=5
StartLimitInterval=60s
StartLimitBurst=3
User=ark
Group=ark
ExecStartPre=/usr/games/steamcmd +login anonymous +force_install_dir /home/ark/server +app_update 376030 +quit
ExecStart=/home/ark/server/ShooterGame/Binaries/Linux/ShooterGameServer TheIsland?listen?SessionName=CustomCloudGaming -server -log
ExecStop=/bin/killall -TERM srcds_linux
[Install]
WantedBy=multi-user.target
~~~

Error: 
~~~
[S_API FAIL] SteamAPI_Init() failed; SteamAPI_IsSteamRunning() failed.
Setting breakpad minidump AppID = 346110
~~~

Solution:
**IGNORE** (see this [link](https://github.com/FezVrasta/ark-server-tools/issues/677))