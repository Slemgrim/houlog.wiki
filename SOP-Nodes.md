## RBD Connected Faces

The `Exploded Scale` value lets you check which faces are connected by comparing face colors. If the faces are not colored, something went wrong.
It can also help to temporarily turn on `Create Constraints` as this will draw a connection line between connected faces. 

[RBD Connected Faces](https://www.sidefx.com/docs/houdini/nodes/sop/rbdconnectedfaces.html)

> **_NOTE:_** if the node doesn't work (all oppositefaces have a value of -1), make sure the connected faces have the **inside** group. This is the case when the pieces are generated manually instead of one of the fracture nodes. I couldn't find a parameter where the name of the group can be changed. 

## RBD Packed Objects

If you wan't to change properties like `Active`, `Deforming`, `Animated` during a simulation, you can do so by specifiying the changing attributes within the `Overwrite Attributes` property of the `RBD Packed Objects` node 

### Steps for deciding a RBD object type:

* Affected by forces or other objects? -> Active (else Static)
* Only if Static:
  * Is the object moving? -> Deforming or Animation
    * Is the collision mesh changing? -> Deforming (else Animated)

### Calculating Mass

There are two ways how the mass of an RBD Packed Object gets calculated. The `Compute Mass` checkbox inside the physical tab toggles between the two methods. 

* Method 1 (Default): The volume of the object gets multiplied by the `Density` attribute. 
* Method 2: The `Mass` attribute directly sets the mass. 
