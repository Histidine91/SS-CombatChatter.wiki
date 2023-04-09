Text substitution in chatter lines requires Combat Chatter v1.13 or later.

The following strings will be replaced in chatter lines as appropriate:

### Officer (captain) name ###
* `$officerName`
* `$officerLastName`/`$officerSurname`
* `$officerFirstName`/`$officerGivenName`

If surname is blank, will use given name instead.

### Ship name ###
* `$shipNameNoPrefix` (guesses the prefix)
* `$shipName`
* `$shipClass`
* `$shipSizeClass` (not supported yet, unless Nex is running)

### Player name ###
* `$playerName`
* `$playerLastName`/`$playerSurname`
* `$playerFirstName`/`$playerGivenName`