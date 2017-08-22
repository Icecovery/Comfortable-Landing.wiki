# ******References and definitions for the part module defined by Comfortable Landing******
******Copy the following code to your CFG file if you need to use them.******
***

******Control Tool******

The base of Comfortable Landing. It will automatically detect other modules and decide when they work. It also shows a button in the right-click menu so the player can enable it at a right time.(Nobody needs an airbag when they landing on the Mun, right?)

If no other Comfortable Landing modules are detected in this CFG, it wouldn't do anything and no button in the right-click menu.

That's no variable of this Module.

References:
```
MODULE
{
	name = CL_ControlTool
}
```
***

******Landing Burn******

It will do a thrust reverser before touchdown, not fall on the ground with the speed of 5-10 meters per second.

That's only one variable of this Module:

`burnAltitude`When will the landing burn start in meter?

References:
```
MODULE
{
	name = CL_LandingBurn
	burnAltitude = 3.0
}
```
***

```
MODULE
{
	name = CL_Buoy
	buoyancyAfterInflated = 1.2
	playSoundPath = ComfortableLanding/Sounds/Inflate_B
	volume = 1.0
}
```
```
MODULE
{
	name = CL_AirBag
	inflateAltitude = 50.0
	crashToleranceAfterInflated = 45.0
	DeflateTransformName = DeflateTransform
	deflateScaleX = 1.0
	deflateScaleY = 1.0
	deflateScaleZ = 1.0
	InflateTransformName = InflateTransform
	inflateScaleX = 0.1
	inflateScaleY = 0.1
	inflateScaleZ = 0.1

	inflateSoundPath = ComfortableLanding/Sounds/Inflate_A
	volume = 1.0
	deflateSoundPath = ComfortableLanding/Sounds/Touchdown
	volume2 = 1.0
}
```
