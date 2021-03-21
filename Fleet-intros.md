**Fleet intros** are played at the start of a battle, if certain requirements are met.

When the player enters a battle, the opposing fleet is checked for eligibility to display its intro. If there are multiple enemy fleets, the best one is picked. The rules are:
* First sort the fleets by their strength (calculated from DP, officers, etc.), descending order, then go through them one by one.
* If any fleet has its intro settings configured modside (see below) that fleet is picked.
* Else, if there is a station whose strength is at least 65% of the player, that fleet is picked.
* Else, if there is a fleet with one of the allowed fleet types (see below) whose strength is at least 80% of the player, that fleet is picked.

## User settings ##
`chatterConfig.json` contains the following settings:
* `fleetIntro`: Enables or disables the feature completely.
* `introSplashFleetTypes`: List of fleet types that are eligible to display an intro.

The font can be changed in `settings.json`.

## Mod settings ##
Intros can be configured for a fleet with the following memory keys:
* `$chatter_introSplash_name`
* `$chatter_introSplash_sprite`
* `$chatter_introSplash_maxPlayerStrength`: If player fleet strength exceeds this value, the intro will not display.