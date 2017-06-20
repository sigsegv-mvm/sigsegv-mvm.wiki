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