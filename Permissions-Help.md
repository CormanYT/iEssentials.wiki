## How do I add permission nodes to a user or group?
**If you are using PermissionsEx, this is what you do:**

| Command | Description |
| --- | --- |
| /pex user (username) add (permission) | Gives user a permission node |
| /pex group (group/rank) add (permission) | Gives group or rank a permission node |

**If you are using GroupManager do this instead:**

| Command | Description |
| --- | --- |
| /manuaddp (username) (permission) | Gives user a permission node |
| /mangaddp (group/rank) (permission node) | Gives group or rank a permission node |

## I have the correct permissions but it won't work!
**In iEssentials, you must have the base and the regular permission. Examples are like this:**

/eco set (player) (amount) requires both iEssentials.eco and iEssentials.eco.set
/word block (word) requires both iEssentials.word and iEssentials.word.block
/clear [player] requires both iEssentials.clear and iEssentials.clear.others

**If your using warps, it can go even further! Let's say you have a warp called HackerTroll, and a hacker on your server is named HackPack. Now, you want to warp him to HackerTroll. It works like this:**

/warp HackerTroll HackPack requires these permissions: iEssentials.warp, iEssentials.warp.others, and iEssentials.warps.HackerTroll

**What about one of the commands not on here?**

You can check the permissions and commands list and it should have it there, then check what you need. Click [here](https://github.com/CormanYT/iEssentials/wiki/Commands-and-Permissions-List) to go to the permissions and commands list.

## Does the permissions count for both aliases and the command itself?

Yes, iEssentials.balance works for /balance and /bal (not /balance <player> or /bal <player>)