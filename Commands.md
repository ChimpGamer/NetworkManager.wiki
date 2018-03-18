# NetworkManager

*Work in progress*

| Command  | Permission | Description |
| ------------- | ------------- | ------------- |
| `/networkmanager` | `networkmanager.admin`  | Shows the help page of the main commands |
| `/networkmanager reload` | `networkmanager.admin`  | Reloads the cache and uploads data to the database |
| `/networkmanager test` | `networkmanager.admin`  | Shows the help page of all test commands |
| `/nmperms` | `networkmanager.permissions` | Shows all commands regarding the permissions |
| `/ban <username> <reason>` | `networkmanager.punishment.ban` | Ban Command |
| `/tempban <username> <duration> <reason> (duration could be 7d for 7 days. 1mo for 1 month etc)` | `networkmanager.punishment.tempban` | Temp Ban Command |
| `/ipban <username> <reason>` | `networkmanager.punishment.ipban` | IP Ban Command |
| `/mute <username> <reason>` | `networkmanager.punishment.mute` | Mute Command |
| `/tempmute <username> <duration> <reason> (duration could be 7d for 7 days. 1mo for 1 month etc)` | `networkmanager.punishment.tempmute` | Temp Mute Command |
| `/ipmute <username> <reason>` | `networkmanager.punishment.ipmute` | IP Mute Command |
| `/kick <username> <reason>` | `networkmanager.punishment.kick` | Kick Command |
| `/warn <username> <reason>` | `networkmanager.punishment.warn` | Warn Command |
| `/note <username> <reason>` | `networkmanager.punishment.note` | Note Command |
| `/unban <username>` | `networkmanager.punishment.unban` | Unban Command |
| `/unmute <username>` | `networkmanager.punishment.unmute` | Unmute Command |

## Permissions
* `/nmperms user [username] add/remove [permission]`
* `/nmperms user [username] clearperms`
* `/nmperms user [username] addgroup [group] (server)`
* `/nmperms user [username] removegroup [group] (server)`
* `/nmperms user [username] setgroup [group] (server)`
* `/nmperms user [username] prefix/suffix set [prefix/suffix]`
* `/nmperms user [username] prefix/suffix remove`
* `/nmperms user [username] haspermission [permission]`
* `/nmperms user [username]`

* `/nmperms groups`
* `/nmperms group [group] create (weight)`
* `/nmperms group [group] delete`
* `/nmperms group [group] add/remove [permission] (server)`
* `/nmperms group [group] clearperms`
* `/nmperms group [group] setdefault [true|false]`
* `/nmperms group [group] prefix/suffix set [prefix/suffix]`
* `/nmperms group [group] prefix/suffix remove`
* `/nmperms group [group] haspermission [permission]`
* `/nmperms group [group] members`
* `/nmperms group [group]`

* `/nmperms reload (global)`

## Chat
* `/staffchat <message>`
* `/staffchat toggle`
* `/adminchat <message>`
* `/adminchat toggle`
* `/chatlock`
* `/clearchat <global/servername>`
* `/chatlog <username>`
* `/msg <username> <message>`
* `/msg toggle`
* `/reply <message>`
* `/helpop <message>`
* `/announce <global/servername> <message>`
* `/socialspy`

## Others
* `/ping (username)`
* `/playtime (username/top)`
* `/find <username>`
* `/gtps`
* `/lookup <username>`
* `/maintenance <toggle/enable/disable/status>`
* `/nick (off/reset/playername) (nickname/off/reset)`
* `/seen <username>`
* `/staff list`
* `/ticket <list/register/create/respond> (password/title/ticket-id) (message)`

# NetworkManager Bridge

* `/nmb (reload)`
* `/tps`
* `/reportsgui (page)`
* `/lookupgui (page/username)`