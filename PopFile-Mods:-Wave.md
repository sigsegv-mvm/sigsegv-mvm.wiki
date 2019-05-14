Explanation
-----------
Block containing multiple string lines; see example below.

If specified in a Wave populator, the `Explanation` block allows the mission author to print text to the chat box when the pre-wave period begins.

This can be used to give hints to players, or explain weird choices you've made, or to tell a story, or just to mess with the players.

Multiple lines can be specified, and colored text is supported.

**Example:**
```
Wave
{
    Explanation [$SIGSEGV]
    {
        Line "First line of the explanation text"
        Line "Second line"
        Line "" // <-- a blank line like this can be used to break up the text a bit
        Line "{red}This text is red, {green}but this text is green, {reset}and this text is back to normal"
        Line "{ff00ff}This line uses a 6-digit HTML-style hexadecimal code (without the '#' character) to specify a custom color"
    }
    
    // ...
}
```

Supported colors:
- Blue
- Red
- Green
- DarkGreen
- Yellow
- Gray
- Any other color, via [hex codes](http://www.w3schools.com/colors/colors_picker.asp)

SentryGun
---------
Block containing multiple sub-keys; see example below.

This is essentially a better version of the already-existing `SentryGun` spawner described in `example.pop`. Its purpose is to spawn a sentry guns at a specific time and place during a wave.

This improved version can only be located right inside of a `Wave` populator; the block cannot be put anywhere else in the pop file.

Each `SentryGun` block must specify where the sentry gun should spawn. Either `HintName` should be used with the name of a `bot_hint_sentrygun` entity on the map where you want the sentry gun to spawn, or a `Position` block should be provided, containing the `X`, `Y`, `Z`, `Pitch`, `Yaw`, and `Roll` parameters of the desired location.

Each `SentryGun` block must also specify which team the sentry gun should spawn as, via the `TeamNum` key. Possible values are `2` for red team and `3` for blue team.

Each `SentryGun` block must also specify the desired level of the sentry gun, via the `Level` key. Allowable values are `1`, `2`, or `3`.

Optionally, a `SentryGun` block may contain a `Delay` key, which specifies the initial delay between the start of the wave and when the sentry should spawn. Omitting this key is equivalent to specifying a `Delay` value of `0.0`, which causes the sentry gun to spawn immediately when the wave starts.

At the end of the wave, any sentries spawned via this block that are still standing will be destroyed.

**Example:**
```
Wave
{
    // ...
    
    // Spawn a sentry gun on a hint entity
    SentryGun [$SIGSEGV]
    {
        HintName "sentry_nest_01" // <-- Name of the bot_hint_sentrygun entity to spawn on
        TeamNum 3                 // <-- Spawn as a blue-team sentry
        Level 3                   // <-- Spawn as a level 3 sentry
                                  // <-- No Delay key specified, so it will spawn right as the wave starts
    }
    
    // Spawn a sentry gun at a manually specified location
    SentryGun [$SIGSEGV]
    {
        Position
        {
            X    "-567.38" // 
            Y    "-813.85" // <-- Manually specified X/Y/Z location
            Z     "516.37" // 
            Pitch   "0.00" // 
            Yaw   "122.35" // <-- Manually specified P/Y/R orientation
            Roll    "0.00" // 
        }
        TeamNum 2          // <-- Spawn as a red-team sentry
        Level 1            // <-- Spawn as a level 1 sentry
        Delay 2.50         // <-- Spawn 2.50 seconds after the wave starts
    }
    
    // ...
}
```

HalloweenBoss
-------------
Block containing multiple sub-keys; see example below.

This provides a way to spawn a Halloween boss NPC during a wave, and it works very similarly to the `SentryGun` block documented above.

Each `HalloweenBoss` block must specify which type of boss to spawn, via a `BossType` key. Possible values are `HHH`, `Merasmus`, and `MONOCULUS`.

Each `HalloweenBoss` block must specify where the boss should spawn, via a `Position` block. The `Position` block must contain `X`, `Y`, and `Z` parameters to indicate the desired spawn location coordinates.

Optionally, a `HalloweenBoss` block may contain a `TeamNum` key, which specifies which team the boss should spawn as. If this key is not included, the boss will spawn on team `5` (the default neither-red-nor-blue team for Halloween NPCs). For HHH and Merasmus, only team `5` is valid. However, in addition to team `5`, MONOCULUS may be spawned on team `2` (red) or team `3` (blue), which works similarly to the team-specific MONOCULUS variant that can be spawned by a spellbook with a rare spell.

Optionally, a `HalloweenBoss` block may contain a `Health` key, which overrides the boss's maximum/starting health. If this key is not included, the boss will use its normal code for computing the boss's health, which is based on the number of active players in the server. That code was not programmed with MvM mode in mind: it counts the total number of players on both red *and* blue teams, and includes bots, but excludes the number of players on the spectator team (note that inactive MvM robots are frequently, but not always, on the spectator team). As a result, the "number of players" it determines will be effectively random, resulting in an accordingly random amount of health. So it is highly recommended to manually set a fixed health amount for the boss via the `Health` key. (Refer to the TF wiki for information on boss health values and the number-of-player formulas used to determine them.)

Optionally, a `HalloweenBoss` block may contain a `Delay` key, which specifies the initial delay between the start of the wave and when the boss should spawn. Omitting this key is equivalent to specifying a `Delay` value of `0.0`, which causes the boss to spawn immediately when the wave starts.

Optionally, a `HalloweenBoss` block for MONOCULUS may contain a `Lifetime` key, which specifies how long the boss will stick around for before leaving. Omitting this key results in a boss with an unlimited lifetime.

It's important to note that the wave will *not* end if any spawned bosses are still alive after all of the non-support robots have been killed; the wave will continue until those bosses are killed off. Bosses which are still waiting for their pre-spawn delay do not count against ending the wave.

**Example:**
```
Wave
{
    // ...
    
    // Spawn the Horseless Headless Horsemann immediately when the wave starts
    HalloweenBoss [$SIGSEGV]
    {
        BossType "HHH"
        Position
        {
            X "666.66" // 
            Y "666.66" // <-- Spawn at this X/Y/Z location
            Z "666.66" // 
        }
        TeamNum    5   // <-- Spawn on team 5 (attack red and blue players)
        Health  5000   // <-- Spawn with 5000 max health
        Delay   0.00   // <-- Spawn 0.00 seconds after the wave starts
    }
    
    // Spawn Merasmus 1 minute after the wave starts
    HalloweenBoss [$SIGSEGV]
    {
        BossType "Merasmus"
        Position
        {
            X "666.66" // 
            Y "666.66" // <-- Spawn at this X/Y/Z location
            Z "666.66" // 
        }
        TeamNum     5  // <-- Spawn on team 5 (attack red and blue players)
        Health  40000  // <-- Spawn with 40000 max health
        Delay   60.00  // <-- Spawn 60.00 seconds after the wave starts
    }
    
    // Spawn a red-team-friendly MONOCULUS 2 minutes after the wave starts
    HalloweenBoss [$SIGSEGV]
    {
        BossType "MONOCULUS"
        Position
        {
            X "666.66" // 
            Y "666.66" // <-- Spawn at this X/Y/Z location
            Z "666.66" // 
        }
        TeamNum     2  // <-- Spawn on team 2 (red team: only attack blue players)
        Health   5000  // <-- Spawn with 5000 max health
        Delay  120.00  // <-- Spawn 120.00 seconds after the wave starts
    }
    
    // ...
}
```

Skeleton
--------
Block containing multiple sub-keys; see example below.

This provides a way to spawn a Halloween skeleton NPC (`tf_zombie`) during a wave, and it works almost exactly the same to the `HalloweenBoss` block documented above.

Each `Skeleton` block must specify which type of skeleton to spawn, via a `SkeletonType` key. Possible values are `Normal`, `King`, and `Small`.

Each `Skeleton` block must specify where the skeleton should spawn, via a `Position` block. The `Position` block must contain `X`, `Y`, and `Z` parameters to indicate the desired spawn location coordinates.

Optionally, a `Skeleton` block may contain a `TeamNum` key, which specifies which team the skeleton should spawn as. If this key is not included, the skeleton will spawn on team `5` (the default neither-red-nor-blue team for Halloween NPCs). Only teams `2` (red), `3` (blue), and `5` (green) are valid. The red- and blue-team skeletons behave similarly to the team-specific skeletons that can be spawned by a spellbook spell (they only attack the other team); and green-team skeletons attack enemies on both red and blue teams.

Optionally, a `Skeleton` block may contain a `Delay` key, which specifies the initial delay between the start of the wave and when the skeleton should spawn. Omitting this key is equivalent to specifying a `Delay` value of `0.0`, which causes the skeleton to spawn immediately when the wave starts.

Optionally, a `Skeleton` block may contain a `Lifetime` key, which specifies how long the skeleton will stick around for before leaving. Omitting this key results in a skeleton with an unlimited lifetime.

Skeleton kings **will** drop rare spells when killed. This is the same as their ordinary non-MvM behavior.

It's important to note that the wave will *not* end if any spawned skeletons are still alive after all of the non-support robots have been killed; the wave will continue until those skeletons are killed off. Skeletons which are still waiting for their pre-spawn delay do not count against ending the wave.

**Example:**
```
Wave
{
    // ...
    
    // Spawn a Skeleton King immediately when the wave starts
    Skeleton [$SIGSEGV]
    {
        SkeletonType "King"
        Position
        {
            X "666.66" // 
            Y "666.66" // <-- Spawn at this X/Y/Z location
            Z "666.66" // 
        }
        TeamNum    5   // <-- Spawn on team 5 (attack red and blue players; green skin)
        Delay   0.00   // <-- Spawn 0.00 seconds after the wave starts
    }
    
    // Spawn a blue-team-friendly Skeleton 1 minute after the wave starts
    // And limit it to a lifetime of 30 seconds 
    Skeleton [$SIGSEGV]
    {
        SkeletonType "Normal"
        Position
        {
            X "666.66" // 
            Y "666.66" // <-- Spawn at this X/Y/Z location
            Z "666.66" // 
        }
        TeamNum      3  // <-- Spawn on team 3 (blue team: only attack red players; blue skin)
        Delay    60.00  // <-- Spawn 60.00 seconds after the wave starts
        Lifetime 30.00  // <-- Despawn 90.00 seconds after the wave starts (if not already killed by then)
    }
    
    // ...
}
```

SoundLoop
---------
Block containing multiple string lines; see example below.

If present, causes one of the given sound file(s), specified with `SoundFile` keys inside the block, to play for the duration of the wave. Tweaking the sound files themselves so that the Source engine will *actually* loop their playback is left as an exercise for the reader.

Specifying multiple `SoundFile` keys inside the `SoundLoop` block will result in the game randomly picking one each time playback begins. Specifying just one `SoundFile` key in the block will result in that sound file always being played.

Specifying a particular `SoundFile` key multiple times can be used to boost its probability of being randomly picked compared to the other keys.

Specifying a `SoundFile` with an empty path (i.e. `SoundFile ""`) means that you want to play no sound at all. You might add entries like this if you want there to be a random chance that no sound loop plays.

**Example:**
```
Wave
{
    // ...
    
    // Loop the sound file located at "sound/loop.wav" during the background of the wave
    SoundLoop [$SIGSEGV]
    {
        SoundFile "loop.wav"
    }
}

Wave
{
    // ...
    
    // Randomly select one of the following sound files to loop during the background of the wave
    SoundLoop [$SIGSEGV]
    {
        SoundFile "loopA.wav" // <-- "sound/loopA.wav"
        SoundFile "loopB.wav" // <-- "sound/loopB.wav"
        SoundFile "loopC.wav" // <-- "sound/loopC.wav"
        SoundFile "loopC.wav" // <-- "sound/loopC.wav"
    }
    // Note that since "loopC.wav" is specified twice here, it will have a 2/4 (50%) chance
    // of being played, compared to the 1/4 (25%) chance that "loopA.wav" and "loopB.wav" have.
}
```

RedTeamWipeCausesWaveLoss
-------------------------
Boolean (0 or 1); default: 0

If set to 1, then if all *non-bot* players on red team are dead at any point while this wave is running, the wave will be considered lost. (In other words: the moment a red-team wipe occurs, effects will occur that are effectively identical to if the bomb had been deployed.)

Exception: if red team doesn't actually contain any human players at all, then this parameter will be ignored. (So an all-bot red team is effectively exempt from the rule.)