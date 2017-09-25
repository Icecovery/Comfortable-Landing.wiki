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

It will do a thrust reverser before touchdown, not fall on the ground with the speed of 5-10 MPS.

The parameters of the engine need to be set using ModuleEngines / ModuleEnginesFX / ModuleEnginesRF such as the code below:

```
MODULE
{
	name = ModuleEnginesFX
	thrustVectorTransformName = thrustTransform
	throttleLocked = True
	exhaustDamage = True
	allowShutdown = False
	powerEffectName = running
	ignitionThreshold = 0.1
	minThrust = 0
	maxThrust = 28
	heatProduction = 550
	EngineType = SolidBooster
	PROPELLANT
	{
		name = SolidFuel
		ratio = 1.0
		DrawGauge = True
	}
	atmosphereCurve
	{
		key = 0 154
		key = 1 118
		key = 6 0.001
	}
}
```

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

******Buoy******

**When it coexist with Airbag, Airbag will not do anything.**

It will deploy a buoy after splashdown.(Not working on land)

The parameters of the deploy buoy need to be set using ModuleAnimateGeneric such as the code below:

```
MODULE
{
	name = ModuleAnimateGeneric
	animationName = Buoy
	startEventGUIName = Deploy
	endEventGUIName = Close
	actionGUIName = Toggle
	restrictedNode = bottom
	allowManualControl = false //Not show a button in the right-click menu
}
```

That's 4 variables of this Module:

`buoyancyAfterInflated`Buoyancy after inflated buoy.

`COBAfterInflated`Center Of Buoyancy after inflated buoy.

`playSoundPath`Inflate sound path.

`volume`Volume of Inflatable sound.

References:
```
MODULE
{
	name = CL_Buoy
	buoyancyAfterInflated = 1.2
        COBAfterInflated = 0.0, 0.0, 0.0
	playSoundPath = ComfortableLanding/Sounds/Inflate_B
	volume = 1.0
}
```
***

******AirBag******

**When it coexist with Buoy, it will not do anything.**

It will deploy an Airbag before landing or splashing so that the pod can touchdown with a high speed and keep the crew safe. It also shows a deflation model after touchdown.

The parameters of the deploy buoy need to be set using ModuleAnimateGeneric such as the code below:

```
MODULE
{
	name = ModuleAnimateGeneric
	animationName = Airbag
	startEventGUIName = Deploy
	endEventGUIName = Close
	actionGUIName = Toggle
	restrictedNode = bottom
	allowManualControl = false //Not show a button in the right-click menu
}
```
That's 13 variables of this Module:

`inflateAltitude`Inflate altitude of the airbag.

`crashToleranceAfterInflated`The crash tolerance (in MPS) after inflated airbag.(It will change back after deflated)

`DeflateTransformName`The Transform Name of the deflation model.

`deflateScale`The scale of the deflation model after touchdown.

`InflateTransformName`The Transform Name of the inflation model.

`inflateScale`The scale of the inflation model after touchdown.

`inflateSoundPath`Inflate sound path.

`volume`Volume of Inflatable sound.

`deflateSoundPath`Deflate sound path.

`volume2`Volume of deflectable sound.

`buoyancyAfterInflated`Buoyancy after inflated airbag.

`COBAfterInflated`Center Of Buoyancy after inflated airbag.

`damageAfterSplashed`Will airbag damage(deflate) after splashed?

References:
```
MODULE
{
	name = CL_AirBag
	inflateAltitude = 50.0
	crashToleranceAfterInflated = 45.0
	DeflateTransformName = DeflateTransform
	deflateScale = 0.0, 0.0, 0.0
	InflateTransformName = InflateTransform
        inflateScale = 0.1, 0.1, 0.1
	inflateSoundPath = ComfortableLanding/Sounds/Inflate_A
	volume = 1.0
	deflateSoundPath = ComfortableLanding/Sounds/Touchdown
	volume2 = 1.0
        buoyancyAfterInflated = 1.2
        COBAfterInflated = 0.0, 0.0, 0.0
        damageAfterSplashed = false
}
```
