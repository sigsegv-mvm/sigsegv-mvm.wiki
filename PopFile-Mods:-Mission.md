SuppressSentryBusterModel
-------------------------
Boolean (0 or 1); default: 0

If set to 1, then whenever a sentry buster from this `Mission` block is spawned, the automatic model change that the game usually does (to force it to use the sentry buster robot model) will be blocked.

This is useful for situations where you would like to utilize the `UseCustomModel` parameter in a `TFBot` block for a sentry buster: without `SuppressSentryBusterModel 1` in the `Mission` block, your custom model choice won't seem to work, because the game actually sets the sentry buster model on sentry buster bots rather late in the spawning process (and in fact it occurs *after* `UseCustomModel` can reasonably operate). Setting `SuppressSentryBusterModel` to 1 ensures that the game's built-in model change simply doesn't occur at all, meaning that whichever custom model you chose will remain in place.