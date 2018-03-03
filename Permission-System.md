**Work in progress**

The `[default]` user is like a template for all new users. So when a new user joins everything applied to [default] will apply on the new user.

## Commands

`/nmperms user <user>`<br>
`/nmperms user <user> promote <ladder>`<br>
`/nmperms user <user> demote <ladder>`<br>
`/nmperms user <user> setrank <group>`<br>
`/nmperms user <user> addgroup <group> (server) (expires)`<br>
`/nmperms user <user> removegroup <group> (server) (expires)`<br>
`/nmperms user <user> add <permission> (server) (world) (expires)`<br>
`/nmperms user <user> remove <permission> (server) (world) (expires)`<br>
`/nmperms user <user> clearperms`<br>
`/nmperms user <user> delete`<br>
`/nmperms user <user> create`<br>
`/nmperms user <user> prefix set/remove <prefix>`<br>
`/nmperms user <user> suffix set/remove <suffix>`<br>
`/nmperms user <user> haspermission <permission> (server) (world)`<br>
`/nmperms groups`<br>
`/nmperms group <group>`<br>
`/nmperms group <group> create (ladder) (rank)`<br>
`/nmperms group <group> delete`<br>
`/nmperms group <group> clearperms`<br>
`/nmperms group <group> add <permission> (server) (world) (expires)`<br>
`/nmperms group <group> remove <permission> (server) (world) (expires)`<br>
`/nmperms group <group> parents add/remove <parent>`<br>
`/nmperms group <group> prefix set <prefix> (server) | ... prefix remove (server)`<br>
`/nmperms group <group> suffix set <suffix> (server) | ... suffix remove (server)`<br>
`/nmperms group <group> setladder <ladder>`<br>
`/nmperms group <group> setrank <rank>`<br>
`/nmperms group <group> rename <name>`<br>
`/nmperms group <group> haspermission <permission> (server) (world)`<br>
`/nmperms group <group> members`<br>
`/nmperms ladders`<br>
`/nmperms haspermission <permission>`<br>
`/nmperms reload  |  /nmperms globalreload`<br>

All server and world parameters can be replaced by "all" to indicate a global setting.<br>
When removing permissions or player groups, all server, world and expiry date parameters can be replaced by "any" to remove any occurrences of that parameter.<br>
Parameters within ()'s are optional parameters.<br>
Parameters within <>'s are required.<br>

## How to

- How do I add a default group: You can use the command `/nmperms user [default] addgroup <group>`
- How do I remove a default group: You can use the command `/nmperms user [default] removegroup <group>`
- How can I create a prefix/suffix with spaces: You can put the prefix/suffix between quotes like "&7[ &c&lNetwork Manager &7]"
- How can I use nmperms in my spigot console: Simple you use `/nmpb`. nmpb stands for NetworkManagerBridgePerms (This requires you to install and configure the NetworkManagerBridge)