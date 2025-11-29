The following tokens will be replaced in chatter lines as appropriate with the appropriate data, if available (e.g. the 'default officer' used on ships without a specific officer will have empty strings for names).

### Officer (captain) name ###
* `$officerName`
* `$officerLastName`/`$officerSurname`
* `$officerFirstName`/`$officerGivenName`
* `$officerFaction`
* `$officerRank`

If surname is blank, will use given name instead.

### Ship name ###
* `$shipNameNoPrefix` (guesses the prefix)
* `$shipName`
* `$shipClass`
* `$shipSizeClass`
* `$shipFaction`

### Player name ###
* `$playerName`
* `$playerLastName`/`$playerSurname`
* `$playerFirstName`/`$playerGivenName`
* `$playerHonorific`

### Fleet commander ###
* `$commanderName`
* `$commanderLastName`/`$commanderSurname`
* `$commanderFirstName`/`$commanderGivenName`
* `$commanderRank`
* `$commanderFaction`
* `$commanderHonorific`

### Enemy ###
* `$enemyCommanderName`
* `$enemyCommanderLastName`
* `$enemyCommanderSurname`
* `$enemyCommanderFirstName`
* `$enemyCommanderGivenName`
* `$enemyCommanderRank`
* `$enemyCommanderFaction`
* `$enemyCommanderHonorific`
* `$enemyFlagshipNameNoPrefix`
* `$enemyFlagshipName* `
* `$enemyFlagshipClass`
* `$enemyFlagshipSizeClass`
* `$enemyFaction`