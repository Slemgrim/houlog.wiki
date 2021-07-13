## Points within radius

[pcfind_radius](https://www.sidefx.com/docs/houdini/vex/functions/pcfind_radius.html) finds nearby points by a given distance and returns them as a list.
Its benefit over the normal **pcfind** function is that it takes in the points radii and therefore is able to not only find points within a given radius but also points which intersect with this radius. 

> **_NOTE:_** the first point in the returned list is always the original point. Check for `list>=2` if you need to check if other points were found

## Cubic Root

[cbrt](https://www.sidefx.com/docs/houdini/vex/functions/cbrt.html) calculates the cubic root;