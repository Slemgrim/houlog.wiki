## Strobing/Pulsating simulation after retime SOP

In order for the `retime SOP` to interpolate simulations properly, it needs consistent IDs throughout the whole simulation. 
If no ID is present, `retime` will have a hard time interpolating. This results in the strobing/pulsating effekt. 

You can change the ID attribute to an arbitrary other consistent attribute within the `attribute` tab of the `retime SOP`. 

> **_NOTE:_** A common source for this issue is deleting/cleaning the ID attribute before caching to disk. 

## Stepped/Edged motion blur on particle simulations in Redshift render

Motion Blur is calculated based on point velocity values. This can result in clearly visible straight motion blur lines instead of smooth curved motion blur. In oder to fix this, go to the `Redshift OBJ->Instancing` tab on the object level of your particles. There you can set the `Point Motion Blur` setting to **Compute sub-frame Geometry**. This will keep Redshift from looking at the velocity point-attribute when creating motion blur. Instead it will calculate the point position at subframes and calculate the blur from it. 

## Jittering objects when copying to simulated particles. 

When objects are copied to points of a particle simulation they sometimes change their rotation rapidly or completely random. 
This can have multiple reasons:

* Points need an **orient** attribute before they are going into the simulation. `Copy to points SOP` will respect the orientation
* Make sure to have a consistent attribute when instancing objects to points. For example **id** or **name**

## Multi Threading

Use `POP Force` over `Gravity` because `POP Force` is multi-threaded. (Needs Confirmation)