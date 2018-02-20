In iEssentials Pre-Alpha 3.1.2 your configuration defaults to this:
`## |-------------|
## | iEssentials |
## |-------------|
currency-prefix: $
starting-balance: 0
nickname-max-length: 45
nickname-prefix: '~'
god-on-disconnect: true
spawn-on-death: true
spawn-on-join: true
ops-name-color: 4
gamemode-on-join: false
attack-join-delay: 10
sudo-disabled: false
commandspy-disabled: false
`
This is in the file path "Your Server/plugins/iEssentials/config.yml".

## One of my configuration values won't work!

If one of your configuration values doesn't work, like ops-name-color, that means it's set to something it's not supposed to be. You'll have to set it to the correct value.
If almost all of your configuration doesn't work, it's best to delete it and then re-configurate it. Every time the server or the script reloads it will give you a new configuration if you don't have one.

## How do the configuration values work?

**currency-prefix**: If you have 5 dollars in your balance, and your currency-prefix option in the configuration is $, then doing /balance will say "Balance: $5". 
**starting-balance**: When a person joins for the first time, they have this much money in their balance.
**nickname-max-length**: This is how long your nickname can be at it's maximum length (including color codes).
**nickname-prefix**: If you have the nickname Troll, and the nickname prefix is '~', then it will show up as the nickname ~Troll.
**god-on-disconnect**: When you leave the server, do you stay in god mode? Set this to "true" if you want to stay in god mode when you rejoin, or set it to "false" if when you leave the server god mode is turned off.
**spawn-on-death**: When you are killed, or die in Minecraft do you respawn at the spawnpoint?
**spawn-on-join**: When you join the server, do you go to the spawn point?
**ops-name-color**: This can get a little bit confusing. What color is a ops name? Either put "none", a letter from "a" to "f", or a number from "0" to "9".
**gamemode-on-join**: Put this as "false" if you don't want a default gamemode when you join. If you want to be in survival mode when you join, put either "0" or "survival". Creative is "1" or "creative". Adventure is "2" or "adventure". Spectator is "3" or "spectator".
**attack-join-delay**: This can also get a little bit complicated. Put this as "false" if you don't want the player in god mode for a few seconds when they join. Otherwise, put a number, the amount of seconds that they are in god mode when they join.
**sudo-disabled**: Disable the /sudo command, people cannot make other players do commands.
**commandspy-disabled**: Block people from spying on the commands you or other people do.

## Anything else?
No! That's all, hope you configurated well!