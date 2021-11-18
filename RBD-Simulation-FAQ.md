## Why cant i see the position and rotation of packed primitives?

The transformation of packed primitives is stored within intrinsic parameters. Turn on intrinsics in the Geometry Spreadsheet to see them.
The values are stored as a 4x4 transformation matrix. To get the matrix using VEX you can use the `primintrinsic` function like so:

```
matrix m = primintrinsic(0, "packedfulltransform", 0);
```

This matrix can then be used to apply the transformation to other geometry.

```
@P = @P * m;
```

That way you can recreate the `transform pieces SOP` in VEX

## Why are my constraints not showing up inside the Simulation?

1. Constraints need to have the primitive attribute `constraint_name`. This name needs to match with the `Data Name` attribute of the constraint node. 
2. The `Constraint Network` node needs to point to the correct geometry source
3. Each constraint point needs to store the name of the piece it is connecting to withing the point attribute `name`.

## Can i make glue constraints to never break?

This can be achieved by setting the strength attribute to `-1`


## How do i get unique names for every instance after copying a prepared and packed RBD mesh multiple times?

The `RBD Unpack` SOP has a setting `Enforce Unique Name Attribute per Instance` which does exactly this.

## Helpful Bullet attributes

* `s@collisiongroup`: Adds objects in the same collision group
* `s@collisionignore`: Ignores collisions within a group of objects (use @collisiongroup)