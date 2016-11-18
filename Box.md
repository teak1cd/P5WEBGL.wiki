file: Box.js
#BoxU,Box

##BoxU
inputs: x,y,z,sx,sy,sy,textureID.<br/>
<br/>
    x: x-position, float<br/>
    y: y-position, float<br/>
    z: z-position, float<br/>
    sx:size-x, float<br/>
    sy:size-y, float<br/>
    sz:size-z, float<br/>
    textureID: index of texture in the levels texture array, intiger<br/>

##Box
inputs: input<br/>
input:list of indexes, uses same inputs in order as BoxU, array.

#####Notes
this function is designed to be called by the level loader.



###Description
when inside the engine.objects array causees the engine to render a box at the defined position with the assigned size.


###Example
`
engine.objects.push(new BoxU(0, 0, 0, 100, 100, 100, 0));
`