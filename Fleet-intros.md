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
* `$chatter_introSplash_sound`
* `$chatter_introSplash_static`
* `$chatter_introSplash_maxPlayerStrength`: If player fleet strength exceeds this value, the intro will not display.

If you don't have access to the fleet, but the flagship hull is known and unique, you can specify mappings in `modSettings.json` (MagicLib's mod configuration file):
```
{
    "chatter":{
        # fleet logo priority: fleet memory key, then flagship-logo mapping here, then faction roundel here, then faction crest
        "flagshipToLogoMap":{
            "my_hull_id":"path/to/image.png",
        }
        "flagshipToNameMap":{
            "my_hull_id":"Super Ultra Elite Fleet",
        },
        "flagshipToSoundMap":{
            "my_hull_id":"alarm_sound_id_in_sounds.json",
        },
        "flagshipsWithStatic":["my_hull_id"],
    }
}
```

If a fleet does not have a sprite specified, it defaults to the faction's *roundel* or *crest*. Roundels are a custom logo for the faction (specific to the Combat Chatter mod) and can be defined in `modSettings.json`:
```
{
    "chatter":{
        "factionRoundels":{
            "hegemony":"graphics/factions/roundel_hegemony.png",
            "independent":"graphics/factions/roundel_neutral_traders.png",
            "luddic_church":"graphics/factions/roundel_luddic_church.png",
            "luddic_path":"graphics/factions/roundel_luddic_path.png",
            "persean":"graphics/factions/roundel_persean_league.png",
            "pirates":"graphics/factions/roundel_pirates.png",
            "remnant":"graphics/factions/roundel_ai_remnant.png",
            "sindrian_diktat":"graphics/factions/roundel_sindrian_diktat.png",
            "tritachyon":"graphics/factions/roundel_tritachyon.png",
        },
    }
}
```
(the images don't need to be in settings.json to be loaded, the mod will load them on application start)

If no roundel is specified, the faction crest will be used.

Factions can also have a sound specified:
```
        "factionSounds":{
            "hegemony":"sounds.json_sound_id",
        },
```