**Work in progress**

## How to use?
1. Enable the RestAPI in the settings.yml (NetworkManager BungeeCord).
2. Make sure the port you are using is open (free) and not blocked by the firewall.
3. Copy the secret. Open the WebInterface and go to settings. Paste the secret in the "secret" text field.
4. Enter the a valid api url. Like http://google.nl:777 or if you use https: https://google.nl:8777.
5. Now you need an addon that works with the RestAPI. You can find one in the Discord (Soon).

If there is something wrong. Always check the console log of the browser. And remember! Your browser cache can be a B!tch.

NOTE: It is recommended to use HTTPS. HTTPS will only be activated if there is a valid keystore file in the keystore-path. HTTP will be disabled if you use HTTPS.

If the RestAPI doesn't work it is probably because you use BungeeCord. For some odd reason the RestAPI doesn't work with BungeeCord but it does with Waterfall. I'm not sure about other forks of BungeeCord.