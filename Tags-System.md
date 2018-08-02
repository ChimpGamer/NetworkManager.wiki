![](https://i.imgur.com/aJmBO9Q.png)

## Requirements
1. The NetworkManagerBridge plugin installed and configured on your spigot server.
2. A Permission system.
3. PlaceholderAPI or MVdWPlaceholderAPI Installed (Depends on where you are gonna use it).
4. A chat plugin that supports PlaceholderAPI or MVdWPlaceholderAPI (You can also just use the tags in a scoreboard plugin or so).

## Installation
1. Enable the tags module (module_tags).
2. Create some tags in the Web Interface or with the command.
3. Assign the permissions `(networkmanager.tags.<Tagname>)`.
4. Put the correct placeholder in your Chat plugin (PAPI: %networkmanager_tag%, MVdW: {networkmanager_tag}).

## Commands
`/tags (Page) - Opens the Tags GUI`<br>
`/tags create <Tagname> <Tag> (Server)`<br>
`/tags delete <Tagname>`<br>
`/tags setdesc <Tagname> <Description>`<br>
`/tags set <Username> <Tagname>`<br>
`/tags unset/clear <Username>`

The server parameter can be replaced with "all" to indicate a global setting.
Parameters within ()'s are optional parameters.
Parameters within <>'s are required.

## Tips
1. In the description the placeholder %newline% is allowed and will create a new line in the Description.