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