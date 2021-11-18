## Camera Angle

Cloes-up effects look better with extrem low camera angles. 

## Transform

### How to get geometry to the world center?

Translate them by `-$CEX`.`-$CEY` and `-$CEZ`.

### How to normalize size of geometry?

You can use the bounding box, get the biggest axis and calculate the inverse from it. 

```
1.0/max(
    max(bbox("../PIECE", D_XSIZE), bbox("../PIECE", D_YSIZE)),
    bbox("../PIECE", D_ZSIZE)
)
```