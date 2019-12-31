* Start AWS instance, the server will update and start automatically via systemd system (commands use systemctl, see examples below)

* Copy the new server IP from AWS

* Add steam to favorites (View -> Servers or follow this [guide](https://nodecraft.com/support/games/ark/how-to-quickly-join-find-your-server-in-game))

* **Use Port 27015**

* Useful commands:

    * systemctl status ark

    * systemctl start/stop ark

    * logs: ls -lrt /home/ark/server/ShooterGame/Saved/Logs

    * startup script: less /lib/systemd/system/ark.service

    * server psef: ps -ef | grep ark