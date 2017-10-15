BotsDropSpells
--------------
Boolean (0 or 1); default: 0

If set to 1, the `tf_spells_enabled` console variable will be enabled, and robots will have a random chance of dropping a spell when killed.

See `SpellDropRateCommon`, `SpellDropRateGiant`, and `GiantsDropRareSpells` for more details.

GiantsDropRareSpells
--------------------
Boolean (0 or 1); default: 0

If set to 1, and `BotsDropSpells` is enabled, then any spells dropped when giant robots are killed will be rare spells instead of normal spells.

SpellDropRateCommon
-------------------
Float (0.00 to 1.00); default: 1.00

Determines the likelihood that each particular non-MiniBoss robot will drop a spell when killed.

Set to 0.00 for a 0% chance, 0.50 for a 50% chance, 1.00 for a 100% chance, or any other value in the range to get the probability you want.

SpellDropRateGiant
------------------
Float (0.00 to 1.00); default: 1.00

Determines the likelihood that each particular MiniBoss robot will drop a spell when killed.

Set to 0.00 for a 0% chance, 0.50 for a 50% chance, 1.00 for a 100% chance, or any other value in the range to get the probability you want.

NoReanimators
-------------
Boolean (0 or 1); default: 0

If set to 1, then reanimators will not appear when defending players are killed. This prevents medics from being able to revive players.

NoMvMDeathTune
--------------
Boolean (0 or 1); default: 0

If set to 1, then the musical sound effect that normally plays when a defender dies will be suppressed for all players.

The sound effect is known as `"MVM.PlayerDied"`, and the filename is `"sound/mvm/mvm_player_died.wav"`.

SniperHideLasers
----------------
Boolean (0 or 1); default: 0

If set to 1, then blue snipers' laser sights will be hidden.

This has the unfortunate-but-necessary side effect that it also hides the laser dot itself, in addition to the laser beam. (There was no good way to hide just the beam, as most of the relevant stuff is done client-side.) This should not affect the Wrangler in any way.

SniperAllowHeadshots
--------------------
Boolean (0 or 1); default: 0

If set to 1, then blue snipers will be granted true critical headshot damage when they shoot an enemy player in the head hitbox.

This applies to both sniper rifles and the Huntsman.

DisableUpgradeStations
----------------------
Boolean (0 or 1); default: 0

If set to 1, then when players walk up to the upgrade station and touch it, the upgrade screen will not appear, and the player will be informed via a center-screen message that upgrades are disabled for the current mission.

RemoveGrapplingHooks
--------------------
Floating-point (0.0+); default: -1.0 (off)

If set to a non-negative value, then the value specifies how many seconds after a grappling hook is fired, it should automatically be removed (cleaned up) by the game. Useful when using the `override projectile type` attribute to make guns fire grappling hook projectiles (which gives the hooks a tendency to clutter up the map and not go away on their own).

ReverseWinConditions
--------------------
Boolean (0 or 1); default: 0

If set to 1, then the win conditions of Mann vs Machine mode will be reversed: if the invaders deploy the bomb, that's considered a "win" and the game advances to the next wave; and if the invaders are all killed off, that's considered a "loss" and the game resets back to the start of the current wave.

Note that this is *extremely* hacky and involves a truly *incredible* amount of bugginess and unpolishedness.

Also note that the loss condition is currently unimplemented.

RedTeamWipeCausesWaveLoss
-------------------------
Boolean (0 or 1); default: 0

If set to 1, then if all *non-bot* players on red team are dead at any point during a running wave, the wave will be considered lost. (In other words: the moment a red-team wipe occurs, effects will occur that are effectively identical to if the bomb had been deployed.)

Exception: if red team doesn't actually contain any human players at all, then this parameter will be ignored. (So an all-bot red team is effectively exempt from the rule.)

MedievalMode
------------
Boolean (0 or 1); default: 0

If set to 1, then Medieval Mode restrictions will be put into effect for the entire duration of the mission, regardless of whether the map was set up to use Medieval Mode.

GrapplingHook
-------------
Boolean (0 or 1); default: 0

Overrides the value of console variable `tf_grapplinghook_enable`.

If set to 1, then players will be allowed to equip and use the grappling hook from Mannpower mode.

RespecEnabled
-------------
Boolean (0 or 1); default: 1

Overrides the value of console variable `tf_mvm_respec_enabled`.

If set to 0, then the Upgrade Refund will be completely disabled for the entire mission.

RespecLimit
-----------
Integer (0 or higher); default: 0

Overrides the value of console variable `tf_mvm_respec_limit`.

This controls the number of refunds a player is allowed to earn during the course of a mission. The default value of 0 means no limit.

BonusRatioHalf
--------------
Floating-point (0.00-1.00); default: 0.95

Overrides the value of console variable `tf_mvm_currency_bonus_ratio_min`.

This controls the percentage of the wave's credits that must be collected to be rewarded with the 50-credit half bonus.

If set to 0.00 or below, then players will receive the half bonus no matter what.

If set higher than 1.00, then players will not receive the half bonus even if they collect all of the credits.

BonusRatioFull
--------------
Floating-point (0.00-1.00); default: 1.00

Overrides the value of console variable `tf_mvm_currency_bonus_ratio_max`.

This controls the percentage of the wave's credits that must be collected to be rewarded with the 100-credit full bonus.

If set to 0.00 or below, then players will receive the full bonus no matter what.

If set higher than 1.00, then players will not receive the full bonus even if they collect all of the credits.

FixedBuybacks
-------------
Boolean (0 or 1); default: 0

Overrides the value of console variable `tf_mvm_buybacks_method`.

If set to 1, then instead of the usual pay-credits-to-buy-back-when-dead system, buybacks will be free, but each player will only be allowed to buyback a limited number of times per wave (see `BuybacksPerWave` below).

BuybacksPerWave
---------------
Integer (0 or higher); default: 3

Overrides the value of console variable `tf_mvm_buybacks_per_wave`.

This setting only matters if `FixedBuybacks` is enabled (see above); the value determines how many times players are allowed to buyback per wave.

DeathPenalty
------------
Integer (no limits); default: 0

Overrides the value of console variable `tf_mvm_death_penalty`.

If set to a positive value, then players will lose this many credits each time they die.

If set to a negative value, then players will *gain* that many credits each time they die.

SentryBusterFriendlyFire
------------------------
Boolean (0 or 1); default: 1

Overrides the value of console variable `tf_bot_suicide_bomb_friendly_fire`.

If set to 0, then sentry buster detonations will not damage the buster's teammates.

Essentially this is intended to restore sentry busters to the way they worked prior to the September 18, 2013 update.

BotPushaway
-----------
Boolean (0 or 1); default: 1

Overrides the value of console variable `tf_avoidteammates_pushaway`.

If set to 0, then bots on the same team will not push each other away when standing in close proximity.

This pushaway force is applied by the game to TFBots that are within a radius of 150 HU of each other (50 HU in PvP modes). Flag carriers are not pushed away by teammates. Medics are not pushed away by non-medic teammates. Non-medic squad members are not pushed away by teammates.

HumansMustJoinTeam
------------------
String ("any", "blue", "red", "spectator"); default: "red"

Overrides the value of console variable `mp_humans_must_join_team`.

In PvP, this convar defaults to "any", but in MvM, it defaults to "red".

By setting it to "blue", for example, you can make it so that when players join the auto team, they will be put on team blue.

AllowJoinTeamBlue
-----------------
Boolean (0 or 1); default: 0

Enables a sigsegv mod for the duration of the mission via changing the value of console variable `sig_mvm_jointeam_blue_allow`.

If set to 1, then players on the server can type the command `jointeam blue` into their console window, and the server will allow them to join the blue team, instead of forcing them to stay on either red team or spectator (as is the case normally).

(No, it's not possible to enable the blue team button in the team selection menu; that button is hardcoded in the client to be disabled when the game is in MvM mode, and there's really no effective way around that from the server side.)	

AllowJoinTeamBlueMax
--------------------
Integer (no limits); default: -1

When `AllowJoinTeamBlue` is enabled, this sets the maximum number of human players that will be allowed to join blue team at any given time, via changing the value of console variable `sig_mvm_jointeam_blue_allow_max`.

When set to -1, no limit is enforced.

BluHumanFlagPickup
------------------
Boolean (0 or 1); default: 0

When `AllowJoinTeamBlue` is enabled, this controls whether human players on blue team will be permitted to pick up the flag when they touch it.

This parameter simply controls the value of console variable `sig_mvm_bluhuman_flag_pickup`.

BluHumanFlagCapture
-------------------
Boolean (0 or 1); default: 0

When `AllowJoinTeamBlue` is enabled, this controls whether human players on blue team that are carrying the flag will be permitted to trigger a capture when they touch the capture zone.

If `BluHumanFlagPickup` is enabled but `BluHumanFlagCapture` is disabled, then blue human players can carry the flag to the bomb hatch, but must then drop it (with `dropitem`) and allow a bot to pick it up and do the capture.

This parameter simply controls the value of console variable `sig_mvm_bluhuman_flag_capture`.

SetCreditTeam
-------------
Integer; default: 0

Enables a sigsegv mod for the duration of the mission via changing the value of console variable `sig_mvm_set_credit_team`.

You can use this parameter to set the team which is allowed to pick up currency packs and be given credits in Mann vs Machine mode. In normal MvM play, only players on red team are allowed to touch and collect currency packs; and red team players are the ones who are given credits whenever they are collected or otherwise given out.

Setting this parameter to 3 (the team number for blue team) makes it so that the players on blue team, rather than red team, are the ones who are allowed to pick up and earn credits.

Setting this parameter to 2 (the team number for red team) should result in essentially no difference from normal MvM credit rules, but with one exception: it allows bots on red team to touch and collect currency packs (something which the game ordinarily disallows them from doing).

EnableDominations
-----------------
Boolean (0 or 1); default: 0

Enables a sigsegv mod for the duration of the mission via changing the value of console variable `sig_mvm_dominations`.

If set to 1, then domination and revenge will be enabled. Typically it's disabled during MvM mode.	

RobotLimit
----------
Integer (minimum 0); default: 22

This alters the maximum number of robots that the MvM population manager will allow to be active at once. Normally, this limit is fixed at 22 and cannot be altered.

Note that changing this limit (up or down) can cause unintuitive changes to the timing and order of the wave spawns in a mission, since it's not uncommon for the number of bots that are able to spawn at a given moment to be limited by the overall robot limit, rather than just by the `WaveSpawn` parameters themselves.

It's also worth noting that after robots are killed, the game waits 5 seconds before it moves those bots back into the pool of spectator bots that are eligible to be re-spawned as "new" robots for later wave spawns. So decreasing the robot limit raises the likelihood that wave spawns might be delayed somewhat while they wait for dead bots to move to spectator; and increasing the robot limit raises the likelihood that wave spawns will have enough spectator bots available to spawn immediately, without waiting.

Decreasing the robot limit too much has the potential to make certain missions get stuck: if a particular subwave of the mission requires that X bots be spawned at once to proceed, and it turns out that it's never actually realistically possible for X bots to spawn due to the overall robot limit having been lowered, then that subwave may never spawn, preventing the mission from progressing past that point.

Increasing the robot limit can be generally desirable, up to a point. MvM servers have 32 total player slots available; yet 6 humans and 22 robots adds up to just 28 slots, which leaves 4 slots extra. So increasing the limit up to, say, 26 (or 25, to still leave a slot free for a human spectator) should generally be safe, and allows for mission designs where 22 robots *just aren't quite enough* for whatever reason.

Going *even higher* than 26 is possible, though it restricts the number of human defenders that can join the server. But if you have an unconventional mission where, for example, blue and red robots battle it out and all humans are meant to just spectate the chaos via SourceTV, then raising the limit to ~31 could make sense. (Note that SourceTV spectators, unlike regular spectators, *do not* take up player slots on the server.) Setting the robot limit higher than 32 is idiotic and won't result in anything useful whatsoever.

Note that, due to a bug fix implemented on my servers, robots that are on red team via having `TF_COND_REPROGRAMMED` applied to them *do count toward the robot limit*. This is necessary: without this change, the population manager would mistakenly allow many more than 22 robots to be active at once (since it was only counting up spectator and blue-team bots to determine if the limit had been reached), which would eventually result in all of the player slots being filled and human players being unable to join the server.

This parameter simply controls the value of console variable `sig_mvm_robot_limit_override`. (For this to have an effect, the `MvM:Robot_Limit` mod must be enabled; i.e. `sig_mvm_robot_limit 1`.)

CustomUpgradesFile
------------------
String specifying custom MvM upgrades file path.

Causes the game to use the specified custom MvM upgrades file for the duration of the mission. When the mission concludes, the upgrades file will be reverted to whichever file was in use before the mission was loaded (whether that be the default `scripts/items/mvm_upgrades.txt` file, or a custom upgrades file set via a mechanism like `ent_fire gamerules SetCustomUpgradesFile "scripts/items/mvm_upgrades_supercustom.txt"`).

The file is implicitly assumed to be located within `scripts/items/`, and so the path should therefore be written *without* the `scripts/items/` prefix; i.e. if you want the game to use `scripts/items/mvm_upgrades_supercustom.txt`, you should use the line `CustomUpgradesFile "mvm_upgrades_supercustom.txt" [$SIGSEGV]`.

DisableSound
------------
String specifying sound script name.

Disables a particular sound from being played. Must be specified as a sound script name, not a sound file name (e.g. `"music.mvm_end_mid_wave"`, not `"sound/music/mvm_end_mid_wave.wav"`).

Can be specified multiple times to disable multiple sounds.

Note that some sounds are generated on the server; some sounds are generated on the client; and some sounds are generated on both the server and the client. This server mod is only capable of disabling sounds which are generated by the server side; disabling sounds which are generated by the client side is simply infeasible.

PrecacheScriptSound, PrecacheSound, PrecacheModel, PrecacheSentenceFile, PrecacheDecal, PrecacheGeneric
-------------------------------------------------------------------------------------------------------
String specifying the name of the thing to precache.

All of these commands do essentially the same thing, which is that they tell the game to precache some sort of file. So if your mission uses a custom model or sound or some other file that the game isn't expecting to need to load (e.g. a Halloween-related model/sound when not on a Halloween map), and that model/sound/etc isn't showing up, you might need to use one of these precache keys to tell the server what it needs to load ahead of time.

PreloadSound, PreloadModel, PreloadSentenceFile, PreloadDecal, PreloadGeneric
-----------------------------------------------------------------------------
String specifying the name of the thing to preload.

These are basically the same as the `Precache` keys described above, except that in addition to precaching the file, they'll also tell the game to pre-load it into memory. You shouldn't do this willy-nilly; so basically, don't use these unless you know exactly what you're doing and why you're doing it.

ItemWhitelist
-------------
Block containing multiple string lines; see example below.

If this block is present, then when players on red team spawn, they will only be allowed to have items that match the entries in the whitelist. The block should contain one or more entries describing items to be allowed. There are a few different entry types, which are described below.

`Classname` entries will apply to items whose entity classname matches the given value. Generally these classnames directly correspond to the `"item_class"` field in the item's definition in the item schema.

`Name` entries will apply to items whose `"name"` field in the item definition in the item schema matches the given value.

`DefIndex` entries will apply to items whose item definition index number in the item schema matches the given value.

Be careful: stock weapons typically have *two* separate entries in the item schema (with two different item definition indexes), called `"TF_WEAPON_WHATEVER"` and `"Upgradeable TF_WEAPON_WHATEVER"`. The former entry is for the Normal-quality, truly-stock weapon that you always have for free no matter what; the latter entry is for other variants of that stock weapon that you can obtain, such as a Strange-quality version. Other weapon variants, like Festive versions, also have their own separate item definitions.

It's fine to use both `ItemWhitelist` and `ItemBlacklist` at the same time; if you do so, then items will only be allowed if they pass both checks (i.e. the item is in the whitelist and is also not in the blacklist).

**Example:**
```
WaveSchedule
{
    ItemWhitelist [$SIGSEGV]
    {
        Classname "tf_wearable"                   // <-- allow all cosmetics
        Name      "TF_WEAPON_MEDIGUN"             // <-- allow the stock Medigun (the Normal quality base item)
        Name      "Upgradeable TF_WEAPON_MEDIGUN" // <-- allow the stock Medigun (other qualities: Strange etc)
        Name      "Festive Medigun 2011"          // <-- allow the stock Medigun (the Festive version)
        Name      "The Kritzkrieg"                // <-- allow the Kritzkrieg
        Name      "The Quick-Fix"                 // <-- allow the Quick-Fix
        Name      "The Vaccinator"                // <-- allow the Vaccinator
        DefIndex  305                             // <-- allow item #305 (The Crusader's Crossbow)
        DefIndex  1079                            // <-- allow item #1079 (Festive Crusader's Crossbow)
        // no other items will be allowed
    }
    
    // ...
}
```

ItemBlacklist
-------------
Block containing multiple string lines; see example below.

If this block is present, then when players on red team spawn, they will only be allowed to have items that *do not* match the entries in the whitelist. The block should contain one or more entries describing items to be disallowed. There are a few different entry types, which are described below.

`Classname` entries will apply to items whose entity classname matches the given value. Generally these classnames directly correspond to the `"item_class"` field in the item's definition in the item schema.

`Name` entries will apply to items whose `"name"` field in the item definition in the item schema matches the given value.

`DefIndex` entries will apply to items whose item definition index number in the item schema matches the given value.

Be careful: stock weapons typically have *two* separate entries in the item schema (with two different item definition indexes), called `"TF_WEAPON_WHATEVER"` and `"Upgradeable TF_WEAPON_WHATEVER"`. The former entry is for the Normal-quality, truly-stock weapon that you always have for free no matter what; the latter entry is for other variants of that stock weapon that you can obtain, such as a Strange-quality version. Other weapon variants, like Festive versions, also have their own separate item definitions.

It's fine to use both `ItemWhitelist` and `ItemBlacklist` at the same time; if you do so, then items will only be allowed if they pass both checks (i.e. the item is in the whitelist and is also not in the blacklist).

**Example:**
```
WaveSchedule
{
    ItemBlacklist [$SIGSEGV]
    {
        Classname "tf_wearable"                   // <-- disallow all cosmetics
        Name      "TF_WEAPON_MEDIGUN"             // <-- disallow the stock Medigun (the Normal quality base item)
        Name      "Upgradeable TF_WEAPON_MEDIGUN" // <-- disallow the stock Medigun (other qualities: Strange etc)
        Name      "Festive Medigun 2011"          // <-- disallow the stock Medigun (the Festive version)
        Name      "The Kritzkrieg"                // <-- disallow the Kritzkrieg
        Name      "The Quick-Fix"                 // <-- disallow the Quick-Fix
        Name      "The Vaccinator"                // <-- disallow the Vaccinator
        DefIndex  305                             // <-- disallow item #305 (The Crusader's Crossbow)
        DefIndex  1079                            // <-- disallow item #1079 (Festive Crusader's Crossbow)
        // all other items will be allowed
    }
    
    // ...
}
```

FlagResetTime
-------------
Block containing multiple sub-keys; see example below.

This block allows you to modify the `ResetTime` of an `item_teamflag` (bomb/flag) entity on the map to a value other than what the map maker decided it should be.

The `Name` field is how you specify which `item_teamflag` to modify, based on its `targetname`. Typically this is `"intel"`, but it could be something else, depending on what the map maker decided to do.

Setting `ResetTime` to `600` or higher on a flag will disable auto-reset for it. Setting `ResetTime` to a value less than `600` will enable auto-reset for it, with the duration specified.

**Example:**
```
WaveSchedule
{
    // ...
    
    // Disable auto-reset for the flag named "intel"
    FlagResetTime [$SIGSEGV]
    {
        Name  "intel"
        ResetTime 600
    }
    
    // Enable auto-reset (after 30 seconds) for the flag named "intel2"
    FlagResetTime [$SIGSEGV]
    {
        Name "intel2"
        ResetTime  30
    }
    
    // ...
}
```

ExtraSpawnPoint
---------------
Block containing multiple sub-keys; see example below.

This block causes an additional `info_player_teamspawn` entity (spawn point) to be spawned into the map for the duration of the mission. The main use case for this is to create new spawn points for use with the `Where` parameters of `WaveSpawn` blocks, to make bots spawn at entirely new locations not originally intended by the map author.

The `ExtraSpawnPoint` block must contain a `Name` key that specifies the target name that the new `info_player_teamspawn` entity will be assigned.

The `ExtraSpawnPoint` block must contain a `TeamNum` key that specifies the team of the spawn point entity. Possible values are `2` for red team and `3` for blue team. (You almost certainly will want `3`, even if you are using bots with `TF_COND_REPROGRAMMED`: if the team number is set to `2`, then regular MvM human defenders will be able to spawn at the spawn point; and reprogrammed MvM invader robots still initially spawn with team number `3`.)

The `ExtraSpawnPoint` block must also contain `X`, `Y`, and `Z` keys, specifying the location of the spawn point entity. Note that this determines where the *bottom* of the spawn point will be; and you don't want the spawn point to be so low that it overlaps with the ground, or it won't work.

**Example:**
```
WaveSchedule
{
    // ...
    
    // Add a spawn point on top of the middle building on mvm_decoy
    ExtraSpawnPoint [$SIGSEGV]
    {
        Name "spawnbot_middle_building" // <-- Name to give the info_player_teamspawn entity
        TeamNum 3                       // <-- Create a blue-team spawn point
        X    "0.0"                      //
        Y "-250.0"                      // <-- X/Y/Z location on the map at which to place the spawn point
        Z  "600.0"                      //
    }
    
    // ...
    
    Wave
    {
        // ...
        
        WaveSpawn
        {
            Where "spawnbot_middle_building" // <-- Make these bots spawn at the extra spawn point we just created
            
            // ...
        }
        
        // ...
    }
    
    // ...
}
```

ExtraTankPath
-------------
Block containing multiple sub-keys. See example.

Allows you to add a series of `path_track` entities to the map so that you can send tanks out on paths that were never originally intended by the map author. This is especially useful on maps like `mvm_mannhattan` that don't have a tank path at all; but it can also be used to add alternative tank paths on maps that already have a regular tank path.

[Video demonstration](https://www.youtube.com/watch?v=zY2JYjtyxCQ); read the description under the video for a link to an example pop file as well as some additional notes.