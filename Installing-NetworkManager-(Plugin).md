![](https://i.imgur.com/ol70dZd.png)

1. Drop the plugin (NetworkManager) in your BungeeCord plugins folder.
2. Start your BungeeCord server.
3. Open the settings.yml located at /plugins/NetworkManager/settings.yml.
4. Enter your MySQL host, port, username, password and database.
5. (Optional) Enable Redis. Enter redis host and password if you set one.
6. Restart your BungeeCord server. It will now create tables and insert some data into it. If you see errors at the 1st run restart your BungeeCord server again. It should now start without errors.

Common issues:
1. If you see something like this: "Could not create connection to database server. Attempted reconnect 3 times. Giving up." it means it couldn't connect to your MySQL database. Check in the setting.yml if you have set the correct settings.