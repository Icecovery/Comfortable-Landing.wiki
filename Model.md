# What do you need in your model

Follow the following to use Comfortable Landing in your mod.

***

**Landing Burn**

Do everything like the normal solid fuel engine, and add `ModuleEnginesFX` and `CL_LandingBurn` to your CFG.

***

**Buoy**

Create a buoy model with an animation, hide it into your model of the pod, and add `ModuleAnimateGeneric` and `CL_Buoy` to your CFG.

***

**AirBag**

Create a full airbag model with an inflated animation, hide it into your model of the pod, and add `ModuleAnimateGeneric` to your CFG.

Then, Create a deflated airbag model, set the size to 0.1,0.1,0.1(or smaller), hide it into your model of the pod.

Last, add `CL_AirBag` to your CFG.

***
	
**Notice**

Make sure that's no other `ModuleAnimateGeneric` in your CFG, use `ModuleColorChanger` to do cabin window color animation.

***

[**References and definitions for the part module defined**](https://github.com/Icecovery/Comfortable-Landing/wiki/CFG-File)

