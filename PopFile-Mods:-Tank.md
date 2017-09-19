DisableSmokestack
-----------------
Boolean (0 or 1); default: 0

If set to 1, then the tank's smokestack particles will be disabled.

Scale
-----
Floating-point (0.00 or higher); default: 1.00

Overrides the model scale of the tank.

A value of 0.50 would make the tank be 50% its normal size; a value of 2.00 would make the tank be 200% its normal size; and so forth.

The collision boxes should be scaled appropriately, but they might not be exactly perfect.

ForceRomeVision
---------------
Boolean (0 or 1); default: 0

If set to 1, then players will see the RomeVision model for the tank, regardless of whether anyone has the Hardy Laurel or what their vision settings are set to.

MaxTurnRate
-----------
Floating-point (0.0 or higher); default: 250.0 (well, technically, the default value is whatever `tf_base_boss_max_turn_rate` is set to on the server)

Overrides the turn speed of the tank. I believe the value is technically in units of degrees per second, but don't quote me on that.

Helpful for making your tanks not look retarded if their path involves very tight turns.

Setting a `MaxTurnRate` value on a tank spawner is basically equivalent to changing the value of `tf_base_boss_max_turn_rate` to the rate you wanted; except that unlike that console variable, which applies globally, `MaxTurnRate` only applies to the tanks spawned by this particular spawner. So it's possible to have multiple tanks from different spawners active on the map simultaneously, turning at different rates, via this custom spawner parameter.

[Video demonstration](https://www.youtube.com/watch?v=-W-RvQPbrZI)

IconOverride
------------
String specifying icon name.

Unlike TFBot spawners, tank spawners don't provide any built-in way to change their wave status icon; it is simply hard-coded to `"tank"` (`materials/hud/leaderboard_class_tank.vmt`), no matter what.

The `IconOverride` parameter essentially works exactly the same way as the `ClassIcon` parameter in `TFBot` spawners: it allows the mission designer to set any icon they want for the spawner, rather than always being limited to the default `"tank"` icon. (And just as with `TFBot`'s `ClassIcon` parameter, keep in mind that setting the icon to `"neato"` will result in the game actually loading `materials/hud/leaderboard_class_neato.vmt`.)

IsMiniBoss
----------
Boolean (0 or 1); default: 1

Normally, tank spawners are all considered miniboss populators, which simply means their wave status icon gets a red background.

Setting this to 0 will reverse that, resulting in a white background for the tank spawner's wave status icon.