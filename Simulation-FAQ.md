## Strobing/Pulsating simulation after retime SOP

In order for the `retime SOP` to interpolate simulations properly, it needs consistent IDs throughout the whole simulation. 
If no ID is present, `retime` will have a hard time interpolating. This results in the strobing/pulsating effekt. 

You can change the ID attribute to an arbitrary other consistent attribute within the `attribute` tab of the `retime SOP`. 

> **_NOTE:_** A common source for this issue is deleting/cleaning the ID attribute before caching to disk. 
