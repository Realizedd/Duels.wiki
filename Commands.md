For more information on permissions, see [Permissions](https://github.com/Realizedd/Duels/wiki/Permissions/).

## <a name="top" href="#wiki-top">•</a>Index
**[Player Commands](#player-commands)**
1. [/duel](#duel)
   - [/duel [username]](#duel-username)
   - [/duel [username] [money]](#duel-username-money)
   - [/duel accept [username]](#duel-accept-username)
   - [/duel deny [username]](#duel-deny-username)
   - [/duel queue](#duel-queue)
   - [/duel queue [kit] [bet]](#duel-queue-kit-bet)
   - [/duel stats](#duel-stats)
   - [/duel stats [username]](#duel-stats-username)
   - [/duel toggle](#duel-toggle)
   - [/duel top [wins\|losses\|kitname]](#duel-top-winslosseskitname)
2. [/spectate](#spectate)
   - [/spectate [username]](#spectate-username)

**[Admin Commands](#admin-commands)**

3. [/duels](#duels)
   - [/duels create [name]](#duels-create-name)
   - [/duels set [name] [1\|2]](#duels-set-name-12)
   - [/duels delete [name]](#duels-delete-name)
   - [/duels info [name]](#duels-info-name)
   - [/duels toggle [name]](#duels-toggle-name)
   - [/duels savekit [name]](#duels-savekit-name)
   - [/duels loadkit [name]](#duels-loadkit-name)
   - [/duels deletekit [name]](#duels-deletekit-name)
   - [/duels setitem [name]](#duels-setitem-name)
   - [/duels useoption [name] [usepermission\|arenaspecific]](#duels-useoption-name-usepermissionarenaspecific)
   - [/duels createqueue [money]](#duels-createqueue-money)
   - [/duels createqueue [money] [kitname]](#duels-createqueue-money-kitname)
   - [/duels deletequeue [money]](#duels-deletequeue-money)
   - [/duels deletequeue [money] [kitname]](#duels-deletequeue-money-kitname)
   - [/duels addsign [money]](#duels-addsign-money)
   - [/duels addsign [money] [kitname]](#duels-addsign-money-kitname)
   - [/duels delsign](#duels-delsign)
   - [/duels list](#duels-list)
   - [/duels setrating [username] [kitname] [amount]](#duels-setrating-username-kitname-amount)
   - [/duels edit [username] [wins\|losses] [amount]](#duels-edit-username-winslosses-amount)
   - [/duels resetrating [username] [kitname\|all]](#duels-resetrating-username-kitnameall)
   - [/duels reset [username]](#duels-reset-username)
   - [/duels setlobby](#duels-setlobby)
   - [/duels playsound [name]](#duels-playsound-name)
   - [/duels reload [module]](#duels-reload-module)
   - [/duels reload](#duels-reload)

***

# <a name="Player Commands" href="#player-commands">•</a>Player Commands
## <a name="duel" href="#duel">•</a>/duel
**Description:**

Displays the help page.

**Usage:**

`/duel`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## <a name="/duel [username]" href="#duel-username">•</a>/duel [username]
**Description:**

Sends a duel request to player.

**Usage:**

`/duel [username]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## <a name="/duel [username] [money]" href="#duel-username-money">•</a>/duel [username] [money]
**Description:**

Sends a duel request to player with given bet.

**Usage:**

`/duel [username] [money]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## <a name="/duel accept [username]" href="#duel-accept-username">•</a>/duel accept [username]
**Description:**

Accepts the duel request from player.

**Usage:**

`/duel accept [username]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## <a name="/duel deny [username]" href="#duel-deny-username">•</a>/duel deny [username]
**Description:**

Denies the duel request from player.

**Usage:**

`/duel deny [username]`

**Permission:**

`duels.duel (default: true)`

[Return to Top](#index)
***
## <a name="/duel queue" href="#duel-queue">•</a>/duel queue
**Description:**

Opens the Queue GUI.

**Usage:**

`/duel queue`

**Permission:**

`duels.queue`

[Return to Top](#index)
***
## <a name="/duel queue [-:kit] [bet]" href="#duel-queue-kit-bet">•</a>/duel queue [-:kit] [bet]
**Description:**

Enters a queue with kit and bet.

**Usage:**

`/duel queue [-:kit] [bet]`

**Permission:**

`duels.queue`

[Return to Top](#index)
***
## <a name="/duel stats" href="#duel-stats">•</a>/duel stats
**Description:**

Displays your duel stats.

**Usage:**

`/duel stats`

**Permission:**

`duels.stats`

[Return to Top](#index)
***
## <a name="/duel stats [username]" href="#duel-stats-username">•</a>/duel stats [username]
**Description:**

Displays duel stats of the player.

**Usage:**

`/duel stats [username]`

**Permission:**

`duels.stats.others`

[Return to Top](#index)
***
## <a name="/duel toggle" href="#duel-toggle">•</a>/duel toggle
**Description:**

Enables/Disables receiving duel requests. Players with **duels.admin** will bypass this option.

**Usage:**

`/duel toggle`

**Permission:**

`duels.toggle`

[Return to Top](#index)
***
## <a name="/duel top [wins\|losses\|kitname]" href="#duel-top-winslosseskitname">•</a>/duel top [wins\|losses\|kitname]
**Description:**

Displays the top 10 players with the most wins, losses, or elo rating for kit.

**Usage:**

`/duel top [wins|losses|kitname]`

**Permission:**

`duels.top`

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
## <a name="/spectate [username]" href="#spectate-username">•</a>/spectate [username]
**Description:**

Spectates a player in duel.

**Usage:**

`/spectate [username]`

**Permission:**

`duels.spectate`

[Return to Top](#index)
***
# <a name="Admin Commands" href="#admin-commands">•</a>Admin Commands
## <a name="/duels" href="#duels">•</a>/duels
**Description:**

Displays the help page.

**Usage:**

`/duels`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## <a name="/duels create [name]" href="#duels-create-name">•</a>/duels create [name]
**Description:**

Creates an arena with given name.

**Usage:**

`/duels create [username]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## <a name="/duels set [name] [1\|2]" href="#duels-set-name-12">•</a>/duels set [name] [1\|2]
**Description:**

Sets the teleport position of an arena.

**Usage:**

`/duels set [name] [1|2]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## <a name="/duels delete [name]" href="#duels-delete-name">•</a>/duels delete [name]
**Description:**

Deletes an arena.

**Usage:**

`/duels delete [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## <a name="/duels info [name]" href="#duels-info-name">•</a>/duels info [name]
**Description:**

Displays information about arena with given name.

**Usage:**

`/duels info [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
***
## <a name="/duels toggle [name]" href="#duels-toggle-name">•</a>/duels toggle [name]
**Description:**

Enables/Disables an arena.

**Usage:**

`/duels toggle [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels savekit [name]" href="#duels-savekit-name">•</a>/duels savekit [name]
**Description:**

Saves a kit with given name.

**Usage:**

`/duels savekit [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels loadkit [name]" href="#duels-loadkit-name">•</a>/duels loadkit [name]
**Description:**

Loads the selected kit to your inventory.

**Usage:**

`/duels loadkit [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels deletekit [name]" href="#duels-deletekit-name">•</a>/duels deletekit [name]
**Description:**

Deletes a kit with given name.

**Usage:**

`/duels deletekit [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels setitem [name]" href="#duels-setitem-name">•</a>/duels setitem [name]
**Description:**

Sets the displayed item for selected kit.

**Usage:**

`/duels setitem [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels useoption [name] [usepermission\|arenaspecific]" href="#duels-useoption-name-usepermissionarenaspecific">•</a>/duels useoption [name] [usepermission\|arenaspecific]
**Description:**

Enable/disable options for kit.

**Usage:**

`/duels useoption [name] [usepermission|arenaspecific]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels createqueue [money]" href="#duels-createqueue-money">•</a>/duels createqueue [money]
**Description:**

Creates a queue with selected bet.

**Usage:**

`/duels createqueue [money]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels createqueue [money] [kitname]" href="#duels-createqueue-money-kitname">•</a>/duels createqueue [money] [kitname]
**Description:**

Creates a queue with selected bet and kit.

**Usage:**

`/duels createqueue [money] [kitname]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels deletequeue [money]" href="#duels-deletequeue-money">•</a>/duels deletequeue [money]
**Description:**

Deletes a queue with the bet.

**Usage:**

`/duels deletequeue [money]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels deletequeue [money] [kitname]" href="#duels-deletequeue-money-kitname">•</a>/duels deletequeue [money] [kitname]
**Description:**

Deletes a queue with bet and kit.

**Usage:**

`/duels deletequeue [money] [kitname]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels addsign [money]" href="#duels-addsign-money">•</a>/duels addsign [money]
**Description:**

Creates a queue sign with selected bet.

**Usage:**

`/duels addsign [money]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels addsign [money] [kitname]" href="#duels-addsign-money-kitname">•</a>/duels addsign [money] [kitname]
**Description:**

Creates a queue sign with selected bet and kit.

**Usage:**

`/duels addsign [money] [kitname]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels delsign" href="#duels-delsign">•</a>/duels delsign
**Description:**

Deletes the queue sign you are looking at.

**Usage:**

`/duels delsign`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels list" href="#duels-list">•</a>/duels list
**Description:**

Displays a list of arenas, kits, and queue signs.

**Usage:**

`/duels list`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels setrating [username] [kitname] [amount]" href="#duels-setrating-username-kitname-amount">•</a>/duels setrating [username] [kitname] [amount]
**Description:**

Sets player's rating for kit.

**Usage:**

`/duels setrating [username] [kitname] [amount]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels edit [username] [wins\|losses] [amount]" href="#duels-edit-username-winslosses-amount">•</a>/duels edit [username] [wins\|losses] [amount]
**Description:**

Sets player's wins or losses to given amount.

**Usage:**

`/duels edit [username] [wins|losses] [amount]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels resetrating [username] [kitname\|all]" href="#duels-resetrating-username-kitnameall">•</a>/duels resetrating [username] [kitname\|all]
**Description:**

Resets specified kit's rating or all ratings for player.

**Usage:**

`/duels resetrating [username] [kitname\|all]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels reset [username]" href="#duels-reset-username">•</a>/duels reset [username]
**Description:**

Resets player's stats.

**Usage:**

`/duels reset [username]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels setlobby" href="#duels-setlobby">•</a>/duels setlobby
**Description:**

Sets duel lobby on your current location.

**Usage:**

`/duels setlobby`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels playsound [name]" href="#duels-playsound-name">•</a>/duels playsound [name]
**Description:**

Plays the selected sound if defined in config.

**Usage:**

`/duels playsound [name]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels reload [module]" href="#duels-reload-module">•</a>/duels reload [module]
**Description:**

Reloads specified module.

**Usage:**

`/duels reload [module]`

**Permission:**

`duels.admin`

[Return to Top](#index)
## <a name="/duels reload" href="#duels-reload">•</a>/duels reload
**Description:**

Reloads the whole plugin.

**Usage:**

`/duels reload`

**Permission:**

`duels.admin`

[Return to Top](#index)