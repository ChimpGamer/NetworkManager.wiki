# NetworkManager

*Work in progress*

| Command  | Permission | Description |
| --- | --- | ------------- |
| `/networkmanager` | `networkmanager.admin`  | Shows the help page of the main commands |
| `/networkmanager reload` | `networkmanager.admin`  | Reloads the cache and uploads data to the database |
| `/networkmanager test` | `networkmanager.admin`  | Shows the help page of all test commands |
| `/nmperms` | `networkmanager.permissions` | Shows all commands regarding the permissions |

<br>

## Punishments
| Command  | Permission | Description |
| --- | --- | ------------- |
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

<br>

## Permissions
| Command  | Permission | Description |
| --- | --- | ------------- |
| `/nmperms user [username] add [permission]` | `networkmanager.permissions.user.add` | User permission add Command |
| `/nmperms user [username] remove[permission]` | `networkmanager.permissions.user.remove` | User permission remove Command |
| `/nmperms user [username] clearperms` | `networkmanager.permissions.user.clearperms` | User clearperms Command |
| `/nmperms user [username] addgroup [group] (server)` | `networkmanager.permissions.user.addgroup` | User add group Command |
| `/nmperms user [username] removegroup [group] (server)` | `networkmanager.permissions.user.removegroup` | User remove group Command |
| `/nmperms user [username] setgroup [group] (server)` | `networkmanager.permissions.user.setgroup` | User set group Command |
| `/nmperms user [username] prefix set [prefix]` | `networkmanager.permissions.user.setprefix` | User set prefix Command |
| `/nmperms user [username] suffix set [suffix]` | `networkmanager.permissions.user.setsuffix` | User set suffix Command |
| `/nmperms user [username] prefix remove` | `networkmanager.permissions.user.removeprefix` | User remove prefixCommand |
| `/nmperms user [username] suffix remove` | `networkmanager.permissions.user.removesuffix` | User remove suffix Command |
| `/nmperms user [username] haspermission [permission]` | `networkmanager.permissions.user.haspermission` | User has permission Command |
| `/nmperms user [username]` | `networkmanager.permissions.user` | User info Command |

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
* `/chatlock <all/servername>`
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