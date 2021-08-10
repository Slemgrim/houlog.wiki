This info referes mostly for Redshift. 

## Colorspace for loaded in Images

* Texture with color information (albedo) will be most likely sRGB. Make sure to check this with the source.
* Textures without color information (Roughness, Normals, Displacement) need to be set to RAW.
* Environment Maps need to be set to *scene-linear REC.709-RGB* unless you have something else like ACES
