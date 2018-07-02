## <a name="top" href="#wiki-top">•</a>Index
**Commands**
1. [/duel](#duel)
   - [/duel [username]](#duel-username)
   - [/duel [username] [money]](#duel-username-money)
   - [/duel accept [username]](#duel-accept-username)
   - [/duel deny [username]](#duel-deny-username)
   - [/duel stats](#duel-stats)
   - [/duel stats [username]](#duel-stats-username)
   - [/duel toggle](#duel-toggle)
   - [/duel top [wins\|losses\|kit name]](#duel-top-winslosseskit-name)
2. [/spectate](#spectate)
   - [/spectate [username]](#spectate-username)

**Admin Commands**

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
   - /duels addsign [name] [money]
   - /duels delsign
   - /duels setrating [name] [kit] [amount]
   - /duels edit [name] [wins\|losses] [amount]
   - /duels resetrating [name] [kit\|all]
   - /duels reset [name]
   - /duels setlobby
   - /duels playsound [name]
   - /duels reload
   - /duels reload [module]

For more information on permissions, see [Permissions](https://github.com/RealizedMC/Duels/wiki/Permissions/).
***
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
## <a name="/duel top [wins\|losses\|kit name]" href="#duel-top-winslosseskit-name">•</a>/duel top [wins\|losses\|kit name]
**Description:**

Displays the top 10 players with the most wins, losses, or elo rating for kit.

**Usage:**

`/duel top [wins\|losses\|kit name]`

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