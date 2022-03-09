This is based on the video by [Diffuse FX](https://www.youtube.com/watch?v=fzRJcGFuPXU&t=438s) it shows how to break glue constraint based on forces. 
Normally glue won't react to forces even though a force attribute is set on the objects. You can check this within the geo spreadsheat of the dopnet. Other constraints like soft constraints react to forces, but are way more expensive to calculate. 

Steps:
---

- Make sure to not "Ignore Mass" on the Force node
- Create Sop Solver and dopimport from same dopnet. Dopnet: "../..", Object Mask: *rbd*, Import Style: Fetch Geometry from DOP Network
- create attrib wrangle
- extract force, mass and position attribute from dop import. (match by name (findattribval))
- create acceleration variable based on force and mass (acc = force/mass)
- set projected position by adding acceleration to copied position. 
- create primitive wrangle
- TODO