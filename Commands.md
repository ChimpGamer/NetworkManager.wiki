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
| `/gban <username> <reason>` | `networkmanager.punishment.gban` | Global Ban Command |
| `/gtempban <username> <duration> <reason> (duration could be 7d for 7 days. 1mo for 1 month etc)` | `networkmanager.punishment.gtempban` | Global Temp Ban Command |
| `/gipban <username> <reason>` | `networkmanager.punishment.gipban` | Global IP Ban Command |
| `/gmute <username> <reason>` | `networkmanager.punishment.gmute` | Global Mute Command |
| `/gtempmute <username> <duration> <reason> (duration could be 7d for 7 days. 1mo for 1 month etc)` | `networkmanager.punishment.gtempmute` | Global Temp Mute Command |
| `/gipmute <username> <reason>` | `networkmanager.punishment.gipmute` | Global IP Mute Command |
| `/gkick <username> <reason>` | `networkmanager.punishment.gkick` | Global Kick Command |
| `/ban <username> <server> <reason>` | `networkmanager.punishment.ban` | Ban Command |
| `/tempban <username> <server> <duration> <reason> (duration could be 7d for 7 days. 1mo for 1 month etc)` | `networkmanager.punishment.tempban` | Temp Ban Command |
| `/ipban <username> <server> <reason>` | `networkmanager.punishment.ipban` | IP Ban Command |
| `/mute <username> <server> <reason>` | `networkmanager.punishment.mute` | Mute Command |
| `/tempmute <username> <server> <duration> <reason> (duration could be 7d for 7 days. 1mo for 1 month etc)` | `networkmanager.punishment.tempmute` | Temp Mute Command |
| `/ipmute <username> <server> <reason>` | `networkmanager.punishment.ipmute` | IP Mute Command |
| `/kick <username> <server> <reason>` | `networkmanager.punishment.kick` | Kick Command |
| `/warn <username> <reason>` | `networkmanager.punishment.warn` | Warn Command |
| `/note <username> <reason>` | `networkmanager.punishment.note` | Note Command |
| `/gunban <username>` | `networkmanager.punishment.gunban` | Global Unban Command |
| `/gunmute <username>` | `networkmanager.punishment.gunmute` | Global Unmute Command |
| `/unban <username>` | `networkmanager.punishment.unban` | Unban Command |
| `/unmute <username>` | `networkmanager.punishment.unmute` | Unmute Command |

<br>

## Permissions
| Command  | Permission | Description |
| --- | --- | ------------- |
| `/nmperms user [username] add [permission]` | `networkmanager.permissions.user.add` | User permission add Command |
| `/nmperms user [username] remove[permission]` | `networkmanager.permissions.user.remove` | User permission remove Command |
| `/nmperms user [username] clearperms` | `networkmanager.permissions.user.clearperms` | User clearperms Command |
| `/nmperms user [username] addgroup [group] (server) (expires)` | `networkmanager.permissions.user.addgroup` | User add group Command |
| `/nmperms user [username] removegroup [group] (server)` | `networkmanager.permissions.user.removegroup` | User remove group Command |
| `/nmperms user [username] setrank [group]` | `networkmanager.permissions.user.setrank` | User set rank Command |
| `/nmperms user [username] promote [ladder]` | `networkmanager.permissions.user.promote` | User promote Command |
| `/nmperms user [username] demote [ladder]` | `networkmanager.permissions.user.demote` | User demote Command |
| `/nmperms user [username] prefix set [prefix]` | `networkmanager.permissions.user.prefix` | User set prefix Command |
| `/nmperms user [username] suffix set [suffix]` | `networkmanager.permissions.user.suffix` | User set suffix Command |
| `/nmperms user [username] prefix remove` | `networkmanager.permissions.user.prefix` | User remove prefixCommand |
| `/nmperms user [username] suffix remove` | `networkmanager.permissions.user.suffix` | User remove suffix Command |
| `/nmperms user [username] haspermission [permission]` | `networkmanager.permissions.user.haspermission` | User has permission Command |
| `/nmperms user [username]` | `networkmanager.permissions.user` | User info Command |
| `/nmperms group [group] create [ladder] [rank]` | `networkmanager.permissions.group.create` | Group create Command |
| `/nmperms group [group] delete` | `networkmanager.permissions.group.delete` | Group delete Command |
| `/nmperms group [group] rename [name]` | `networkmanager.permissions.group.rename` | Group rename Command |
| `/nmperms group [group] setladder [ladder]` | `networkmanager.permissions.group.setladder` | Group setladder Command |
| `/nmperms group [group] setrank [rank]` | `networkmanager.permissions.group.setrank` | Group setrank Command |
| `/nmperms group [group] rename [name]` | `networkmanager.permissions.group.rename` | Group rename Command |
| `/nmperms group [group] add [permission] (server) (world) (expires)` | `networkmanager.permissions.group.add` | Group add permission Command |
| `/nmperms group [group] remove [permission] (server) (world) (expires)` | `networkmanager.permissions.group.remove` | Group remove permission Command |
| `/nmperms group [group] parents` | `networkmanager.permissions.group.parents` | Group parent Command |
| `/nmperms group [group] parents remove [parent]` | `networkmanager.permissions.group.parents` | Group remove parent Command |
| `/nmperms group [group] parents add [parent]` | `networkmanager.permissions.group.parents` | Group add parent Command |
| `/nmperms group [group] parents remove [parent]` | `networkmanager.permissions.group.parents` | Group remove parent Command |
| `/nmperms group [group] clearperms` | `networkmanager.permissions.group.clearperms` | Group clearperms Command |
| `/nmperms group [group] prefix set [prefix]` | `networkmanager.permissions.group.prefix` | Group prefix Command |
| `/nmperms group [group] suffix set [suffix]` | `networkmanager.permissions.group.suffix` | Group suffix Command |
| `/nmperms group [group] prefix remove` | `networkmanager.permissions.group.prefix` | Group prefix Command |
| `/nmperms group [group] suffix remove` | `networkmanager.permissions.group.suffix` | Group suffix Command |
| `/nmperms group [group] haspermission [permission]` | `networkmanager.permissions.group.haspermission` | Group haspermission Command |
| `/nmperms group [group] members` | `networkmanager.permissions.group.members` | Group members Command |
| `/nmperms group [group]` | `networkmanager.permissions.group` | Group info Command |
| `/nmperms groups` | `networkmanager.permissions.groups` | Groups Command |
| `/nmperms ladders` | `networkmanager.permissions.ladders` | ladders Command |
| `/nmperms reload (global)` | `networkmanager.permissions.reload` | reload Command |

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