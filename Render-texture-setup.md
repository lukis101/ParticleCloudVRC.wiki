To have a different particle amount:
* In animation activate the appropriate*(1) mesh object of the 3 included.
* Resize*(2) both render textures named _"PCloud_buff"_.
* Set _"Mesh divisions"_ property in _"mat_PCloud_mesh"_ material to match with the used mesh size.

 _*(1)_ The _8x8_ mesh can be used with render textures up to `1024x512` giving _512²≈**262k**_ particles. For higher amounts use _16x16_ (which maxes out at _1024²≈**1M**_ particles) 
  
 _*(2)_ The render texture height should be a multiple of mesh resolution with multiplier up to `64`  
For e.g. with _8x8_ mesh: _8,16,24,32,.._ and up to _8*64_  
The width should be **double the height**
