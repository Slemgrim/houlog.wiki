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