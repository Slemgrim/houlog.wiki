## Container

Make sure to use the same dicing size on all volumes. This saves a lot of headache later on. Either make a config null node somewhere or just referenc the dicing sice of the container to all other nodes with dicing size (Smoke Objekt VOP, CollisionSource SOP, Volumerasterize SOP). 

Start small with the dicing and increase it later when your setup works. When you work with noises check the noise frequency after increasing the dicing because more details of the noise will be visible and maybe look bad. 

## Fog Noise

An easy and fast way to introduce noise into volumes is the [VolumeNoiseFog SOP](https://www.sidefx.com/docs/houdini/nodes/sop/volumenoisefog.html) or the [VolumeAdjustFog SOP](https://www.sidefx.com/docs/houdini/nodes/sop/volumeadjustfog.html). More complicated things can be done with custom Volume VOP networks. Remember to layer your noise for pretty results. 

Also introduce at least a little noise in all your fog volumes (density, temperature)

You can build different fog volumes separately and just merge them together afterwards.

## Velocity Volume

Use velocity volumes for moving your fog around (in addition to the buoyancy of the temperature field). Use it for a general initial movement but also as an extra for colliding sources. (Volume Collider with vel field + extra vel field) 



