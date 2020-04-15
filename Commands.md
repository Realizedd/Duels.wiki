
For more information on permissions, see [Permissions](https://github.com/Realizedd/Duels/wiki/Permissions/).

## Index
**[Player Commands](#player-commands)**
1. [/duel](#duel)
   - [/duel [username]](#duel-username)
   - [/duel [username] [money]](#duel-username-money)
   - [/duel accept [username]](#duel-accept-username)
   - [/duel deny [username]](#duel-deny-username)
   - [/duel stats](#duel-stats)
   - [/duel stats [username]](#duel-stats-username)
   - [/duel toggle](#duel-toggle)
   - [/duel top [-\|wins\|losses\|kit]](#duel-top--winslosseskit)
2. [/queue](#queue)
   - [/queue join [-\|kit] [bet]](#queue-join--kit-bet)
   - [/queue leave](#queue-leave)
3. [/spectate](#spectate)
   - [/spectate [username]](#spectate-username)

**[Admin Commands](#admin-commands)**

3. [/duels](#duels)
   - [/duels create [name]](#duels-create-name)
   - [/duels set [name] [1\|2]](#duels-set-name-12)
   - [/duels delete [name]](#duels-delete-name)
   - [/duels info [name]](#duels-info-name)
   - [/duels toggle [name]](#duels-toggle-name)
   - [/duels tp [name] <-2>](#duels-tp-name--2)
   - [/duels savekit <-o> [name]](#duels-savekit--o-name)
   - [/duels loadkit [name]](#duels-loadkit-name)
   - [/duels deletekit [name]](#duels-deletekit-name)
   - [/duels setitem [name]](#duels-setitem-name)
   - [/duels options [name]](#duels-options-name)
   - [/duels bind [name]](#duels-bind-name)
   - [/duels createqueue [money] [-\|kit]](#duels-createqueue-money--kit)
   - [/duels deletequeue [money] [-\|kit]](#duels-deletequeue-money--kit)
   - [/duels addsign [money] [-\|kit]](#duels-addsign-money--kit)
   - [/duels delsign](#duels-delsign)
   - [/duels list](#duels-list)
   - [/duels setrating [username] [-\|kit] [amount]](#duels-setrating-username--kit-amount)
   - [/duels edit [username] [add\|remove\|set] [wins\|losses] [amount]](#duels-edit-username-addremoveset-winslosses-amount)
   - [/duels resetrating [username] [-\|kit\|all]](#duels-resetrating-username--kitall)
   - [/duels reset [username]](#duels-reset-username)
   - [/duels setlobby](#duels-setlobby)
   - [/duels lobby](#duels-lobby)
   - [/duels playsound [name]](#duels-playsound-name)
   - [/duels reload \<module>](#duels-reload-module)

***
# Player Commands
## <a name="/duel" href="#duel">•</a>/duel
**Description:**

Displays the help page.

**Usage:**

`/duel`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## /duel [username]
**Description:**

Sends a duel request to player.

**Usage:**

`/duel [username]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## /duel [username] [money]
**Description:**

Sends a duel request to player with given bet.

**Usage:**

`/duel [username] [money]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## /duel accept [username]
**Description:**

Accepts the duel request from player.

**Usage:**

`/duel accept [username]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## /duel deny [username]
**Description:**

Denies the duel request from player.

**Usage:**

`/duel deny [username]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## /duel stats
**Description:**

Displays your duel stats.

**Usage:**

`/duel stats`

**Permission:**

`duels.stats`

[Return to Top](#index)
***
## /duel stats [username]
**Description:**

Displays duel stats of the player.

**Usage:**

`/duel stats [username]`

**Permission:**

`duels.stats.others`

[Return to Top](#index)
***
## /duel toggle
**Description:**

Enables/Disables receiving duel requests. Players with **duels.admin** will bypass this option.

**Usage:**

`/duel toggle`

**Permission:**

`duels.toggle`

[Return to Top](#index)
***
## /duel top [-|wins|losses|kit]
**Description:**

Displays the top 10 players with the most wins, losses, or elo rating for kit.

For no kit, enter `-`.

**Usage:**

`/duel top [-|wins|losses|kit]`

**Permission:**

`duels.top`

[Return to Top](#index)
***
## <a name="/queue" href="#queue">•</a>/queue
**Description:**

Opens the queues GUI.

**Usage:**

`/queue`

**Permission:**

`duels.queue`

[Return to Top](#index)
***
## /queue join [-|kit] [bet]
**Description:**

Enters a queue with kit and bet.

**Usage:**

`/queue join [-|kit] [bet]`

**Permission:**

`duels.queue`

[Return to Top](#index)
***
## /queue leave
**Description:**

Leaves your current queue.

**Usage:**

`/queue leave`

**Permission:**

`duels.queue`

[Return to Top](#index)
***
## <a name="/spectate" href="#spectate">•</a>/spectate
**Description:**

Displays the help page.

**Usage:**

`/spectate`

**Permission:**

`duels.spectate`

[Return to Top](#index)
***
## /spectate [username]
**Description:**

Spectates a player in duel.

**Usage:**

`/spectate [username]`

**Permission:**

`duels.spectate`

[Return to Top](#index)
***
# Admin Commands
## <a name="/duels" href="#duels">•</a>/duels
**Description:**

Displays the help page.

**Usage:**

`/duels`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels create [name]
**Description:**

Creates an arena with given name.

**Usage:**

`/duels create [username]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels set [name] [1|2]
**Description:**

Sets the teleport position of an arena.

**Usage:**

`/duels set [name] [1|2]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels delete [name]
**Description:**

Deletes an arena.

**Usage:**

`/duels delete [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels info [name]
**Description:**

Displays information about arena with given name.

**Usage:**

`/duels info [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels toggle [name]
**Description:**

Enables/Disables an arena.

**Usage:**

`/duels toggle [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels tp [name] <-2>
**Description:**

Teleports to an arena's first spawnpoint. Append the option `-2` to teleport to the second spawnpoint!

**Usage:**

`/duels tp [name] <-2>`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels savekit <-o> [name]
**Description:**

Saves a kit with given name. Use the parameter `-o` to overwrite existing kit.

**Usage:**

`/duels savekit <-o> [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels loadkit [name]
**Description:**

Loads the selected kit to your inventory.

**Usage:**

`/duels loadkit [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels deletekit [name]
**Description:**

Deletes a kit with given name.

**Usage:**

`/duels deletekit [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels setitem [name]
**Description:**

Sets the displayed item for selected kit.

**Usage:**

`/duels setitem [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels options [name]
**Description:**

Opens the options GUI for kit.

**Usage:**

`/duels options [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels bind [name]
**Description:**

Opens the arena bind GUI for kit.

**Usage:**

`/duels bind [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels createqueue [money] [-|kit]
**Description:**

Creates a queue with selected bet and kit.

For no kit, enter `-`.

**Usage:**

`/duels createqueue [money] [-|kit]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels deletequeue [money] [-|kit]
**Description:**

Deletes a queue with bet and kit.

For no kit, enter `-`.

**Usage:**

`/duels deletequeue [money] [-|kit]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels addsign [money] [-|kit]
**Description:**

Creates a queue sign with selected bet and kit.

For no kit, enter `-`.

**Usage:**

`/duels addsign [money] [-|kit]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels delsign
**Description:**

Deletes the queue sign you are looking at.

**Usage:**

`/duels delsign`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels list
**Description:**

Displays a list of arenas, kits, queues, queue signs, and the lobby location.

**Usage:**

`/duels list`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels setrating [username] [-|kit] [amount]
**Description:**

Sets player's rating for kit.

**Usage:**

`/duels setrating [username] [-|kit] [amount]`

For no kit, enter `-`.

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels edit [username] [add|remove|set] [wins|losses] [amount]
**Description:**

Add/remove/set the amount of wins/losses for player.

**Usage:**

`/duels edit [username] [add|remove|set] [wins|losses] [amount]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels resetrating [username] [-|kit|all]
**Description:**

Resets specified kit's rating or all ratings for player.

**Usage:**

`/duels resetrating [username] [-|kit|all]`

For no kit, enter `-`.

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels reset [username]
**Description:**

Resets player's stats.

**Usage:**

`/duels reset [username]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels setlobby
**Description:**

Sets duel lobby on your current location.

**Usage:**

`/duels setlobby`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels lobby
**Description:**

Teleports to duel lobby.

**Usage:**

`/duels lobby`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels playsound [name]
**Description:**

Plays the selected sound if defined in config.

**Usage:**

`/duels playsound [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## /duels reload \<module\>
**Description:**

Reloads a specific module or the whole plugin.

**Usage:**

`/duels reload <module>`

**Permission:**

`duels.admin`

[Return to Top](#index)
***