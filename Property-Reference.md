
# Property reference

 * [all](#all)
 * [object](#object)
 * [object(line)](#objectline)
 * [object(point)](#objectpoint)
 * [object(surface)](#objectsurface)
 * [object(volume)](#objectvolume)
 * [object(vector)](#objectvector)
 * [object(tracer)](#objecttracer)
 * [object(shape)](#objectshape)
 * [colourbar](#colourbar)
 * [colourmap](#colourmap)
 * [global](#global)
 * [view](#view)
 * [global](#global)
 * [view](#view)
 * [global](#global)
 * [view](#view)
 * [global](#global)

### all

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*renderers*       | object     | [["labels"],["points","sortedpoints","particles","spheres"],["quads","grid"],["triangles","sortedtriangles","mesh","surface"],["vectors","arrows"],["tracers","streamlines"],["lines","sortedlines","links","tubes"],["shapes"],["volume","volumes"],["screen","fullscreen"]] | Holds list of available renderer types that can be created and their aliases, grouped in order of base types (label/point/grid/tri/vector/tracer/line/shape/volume/screen) read only.|
|*renderlist*      | string     | "sortedtriangles quads vectors tracers shapes sortedpoints labels lines volume screen" | List of default renderers created and order they are displayed. For valid types see "renderers" property.|
|*glyphrenderlist* | string     | "sortedtriangles points lines" | List of renderers created for glyph rendering and order they are displayed.|
|*font*            | string     | "vector"       | Font typeface vector/small/fixed/sans/serif|
|*fontscale*       | real       | 1.0            | Font scaling, note that only the 'vector' font scales well|
|*fontcolour*      | colour     | [0,0,0,0]      | Font colour RGB(A)|

### object

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*name*            | string     | ""             | Name of object|
|*visible*         | boolean    | true           | Set to false to hide object|
|*geometry*        | string     | "points"       | Geometry renderer type to load into when adding new data|
|*renderer*        | string     | ""             | Create a custom renderer using label provided instead of using the default renderers, type of renderer created based on the "geometry" property|
|*shaders*         | object     | []             | Custom shaders for rendering object, either filenames or source strings, provide either [fragment], [vertex, fragment] or [geometry, vertex, fragment]|
|*uniforms*        | object     | []             | Custom shader uniforms for rendering objects, list of uniform names, will be copied from property data|
|*steprange*       | boolean    | true           | Calculate dynamic range values per step rather than over full time range|
|*lit*             | boolean    | true           | Apply lighting to object|
|*cullface*        | boolean    | false          | Cull back facing polygons of object surfaces|
|*wireframe*       | boolean    | false          | Render object surfaces as wireframe|
|*flat*            | boolean    | false          | Renders surfaces as flat shaded, lines/vectors/tracers as 2d, faster but no 3d or lighting|
|*depthtest*       | boolean    | true           | Set to false to disable depth test when drawing object so always drawn regardless of 3d position|
|*depthwrite*      | boolean    | true           | Set to false to disable depth buffer write when drawing object, so other objects behind it will still be drawn and will appear in front if drawn after this object|
|*dims*            | integer[3] | [0,0,0]        | width/height/depth override for geometry|
|*rotatable*       | boolean    | false          | Set to true to apply the view rotation to this object|
|*shift*           | real       | 0.0            | Apply a shift to object position by this amount multiplied by model size, to fix depth fighting when visualising objects drawn at same depth|
|*colour*          | colour     | [0,0,0,255]    | Object colour RGB(A)|
|*colourmap*       | string     | ""             | name of the colourmap to use|
|*opacitymap*      | string     | ""             | name of the opacity colourmap to use|
|*opacity*         | real [0,1] | 1.0            | Opacity of object where 0 is transparent and 1 is opaque|
|*brightness*      | real [-1,1] | 0.0            | Brightness of object from -1 (full dark) to 0 (default) to 1 (full light)|
|*contrast*        | real [0,2] | 1.0            | Contrast of object from 0 (none, grey) to 2 (max)|
|*saturation*      | real [0,2] | 1.0            | Saturation of object from 0 (greyscale) to 2 (fully saturated)|
|*ambient*         | real [0,1] | 0.4            | Ambient lighting level (background constant light)|
|*diffuse*         | real [0,1] | 0.65           | Diffuse lighting level (shading light/dark)|
|*specular*        | real [0,1] | 0.0            | Specular highlight lighting level (spot highlights)|
|*shininess*       | real [0,1] | 0.5            | Specular shininess factor, controls size of highlight|
|*lightpos*        | real[3]    | [0.1,-0.1,2.0] | Light position X Y Z relative to camera position (follows camera)|
|*clip*            | boolean    | true           | Allow object to be clipped|
|*clipmap*         | boolean    | true           | Clipping mapped to range normalised [0,1]|
|*xmin*            | real [0,1] | 1.0            | Object clipping, minimum x|
|*ymin*            | real [0,1] | 1.0            | Object clipping, maximum y|
|*zmin*            | real [0,1] | 1.0            | Object clipping, minimum z|
|*xmax*            | real [0,1] | 0.0            | Object clipping, maximum x|
|*ymax*            | real [0,1] | 0.0            | Object clipping, maximum y|
|*zmax*            | real [0,1] | 0.0            | Object clipping, maximum z|
|*filters*         | object     | []             | Filter list|
|*glyphs*          | integer [0,n] | 2              | Glyph quality 0=none, 1=low, higher=increasing triangulation detail (arrows/shapes etc)|
|*scaling*         | real       | 1.0            | Object scaling factor|
|*texture*         | string     | ""             | Apply a texture, either external texture image file path to load or colourmap|
|*fliptexture*     | boolean    | true           | Flip texture image after loading, usually required|
|*repeat*          | boolean    | false          | Repeat texture image enabled, default is clamp to edges|
|*colourby*        | string or integer | 0              | Index or label of data set to colour object by (requires colour map)|
|*opacityby*       | string or integer | ""             | Index or label of data set to apply transparency to object by (requires opacity map)|

### object(line)

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*limit*           | real       | 0              | Line length limit, can be used to skip drawing line segments that cross periodic boundary|
|*link*            | boolean    | false          | To chain line vertices into longer lines set to true|
|*scalelines*      | real       | 1.0            | Line scaling multiplier, applies to all line objects|
|*linewidth*       | real       | 1.0            | Line width scaling|
|*tubes*           | boolean    | false          | Draw lines as 3D tubes|

### object(point)

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*pointsize*       | real       | 1.0            | Point size scaling|
|*pointtype*       | integer/string | 1              | Point type 0/blur, 1/smooth, 2/sphere, 3/shiny, 4/flat|
|*scalepoints*     | real       | 1.0            | Point scaling multiplier, applies to all points objects|
|*sizeby*          | string or integer | ""             | Index or label of data set to apply to point sizes|

### object(surface)

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*opaque*          | boolean    | false          | If opaque flag is set skips depth sorting step and allows individual surface properties to be applied|
|*optimise*        | boolean    | true           | Disable this flag to skip the mesh optimisation step|
|*vertexnormals*   | boolean    | true           | Disable this flag to skip calculating vertex normals|
|*flip*            | boolean    | false          | Set this flag to reverse the surface faces (currently implemented for grids only)|

### object(volume)

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*power*           | real       | 1.0            | Power used when applying transfer function, 1.0=linear mapping|
|*samples*         | integer    | 256            | Number of samples to take per ray cast, higher = better quality, but slower|
|*density*         | real       | 5.0            | Density multiplier for volume data|
|*isovalue*        | real       | 0.0            | Isovalue for dynamic isosurface|
|*isovalues*       | real[]     | []             | Isovalues to extract from volume into mesh isosurface|
|*isoalpha*        | real [0,1] | 1.0            | Transparency value for isosurface|
|*isosmooth*       | real       | 0.1            | Isosurface smoothing factor for normal calculation|
|*isowalls*        | boolean    | true           | Connect isosurface enclosed area with walls|
|*tricubicfilter*  | boolean    | false          | Apply a tricubic filter for increased smoothness|
|*minclip*         | real       | 0.0            | Minimum density value to map, lower discarded|
|*maxclip*         | real       | 1.0            | Maximum density value to map, higher discarded|
|*compresstextures*| boolean    | false          | Compress volume textures where possible|
|*texturesize*     | int[3]     | [0,0,0]        | Volume texture size limit (for crop)|
|*textureoffset*   | int[3]     | [0,0,0]        | Volume texture offset (for crop)|

### object(vector)

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*scalemax*        | real       | 0.0            | Length scaling maximum, sets the range over which vectors will be scaled [0,scalemax]. Default automatically calculated based on data max|
|*arrowhead*       | real       | 5.0            | Arrow head size as a multiple of length or radius, if < 1.0 is multiple of length, if > 1.0 is multiple of radius|
|*scalevectors*    | real       | 1.0            | Vector scaling multiplier, applies to all vector objects|
|*radius*          | real       | 0.02           | Arrow shaft radius as ratio of vector length|
|*thickness*       | real       | 0.0            | Arrow shaft thickness as fixed value (overrides "radius")|
|*length*          | real       | 0.0            | Arrow fixed length, default is to use vector magnitude|
|*normalise*       | real       | 1.0            | Normalisation factor to adjust between vector arrows scaled to their vector length or all arrows having a constant length. If 0.0 vectors are scaled to their vector length, if 1.0 vectors are all scaled to the constant "length" property (if property length=0.0, this is ignored).|
|*autoscale*       | boolean    | true           | Automatically scale vectors based on maximum magnitude|

### object(tracer)

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*steps*           | integer    | 0              | Number of time steps to trace particle path|
|*taper*           | boolean    | true           | Taper width of tracer arrow up as we get closer to current timestep|
|*fade*            | boolean    | false          | Fade opacity of tracer arrow in from transparent as we get closer to current timestep|
|*connect*         | boolean    | true           | Set false to render tracers as points instead of connected lines|
|*scaletracers*    | real       | 1.0            | Tracer scaling multiplier, applies to all tracer objects|

### object(shape)

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*shapewidth*      | real       | 1.0            | Shape width scaling factor|
|*shapeheight*     | real       | 1.0            | Shape height scaling factor|
|*shapelength*     | real       | 1.0            | Shape length scaling factor|
|*shape*           | integer    | 0              | Shape type: 0=ellipsoid, 1=cuboid|
|*scaleshapes*     | real       | 1.0            | Shape scaling multiplier, applies to all shape objects|
|*widthby*         | string or integer | "widths"       | Index or label of data set to apply to shape widths|
|*heightby*        | string or integer | "heights"      | Index or label of data set to apply to shape heights|
|*lengthby*        | string or integer | "lengths"      | Index or label of data set to apply to shape lengths|

### colourbar

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*colourbar*       | boolean    | false          | Indicates object is a colourbar|
|*align*           | string     | "bottom"       | Alignment of colour bar to screen edge, top/bottom/left/right|
|*size*            | real[2]    | [0,0]          | Dimensions of colour bar (length/breadth) in pixels or viewport size ratio|
|*ticks*           | integer    | 0              | Number of additional tick marks to draw besides start and end|
|*tickvalues*      | real[]     | []             | Values of intermediate tick marks|
|*printticks*      | boolean    | true           | Set to false to disable drawing of intermediate tick values|
|*format*          | string     | "%.5g"         | Format specifier for tick values, eg: %.3[f/e/g] standard, scientific, both|
|*scalevalue*      | real       | 1.0            | Multiplier to scale tick values|
|*outline*         | integer    | 1.0            | Outline width to draw around colour bar|
|*offset*          | real       | 0              | Margin to parallel edge in pixels or viewport size ratio|
|*position*        | real       | 0              | Margin to perpendicular edge in pixels or viewport size ratio, >0=towards left/bottom, 0=centre (horizontal only), <0=towards right/top|
|*binlabels*       | boolean    | false          | Set to true to label discrete bins rather than tick points|

### colourmap

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*logscale*        | boolean    | false          | Set to true to use log scales|
|*discrete*        | boolean    | false          | Set to true to apply colours as discrete values rather than gradient|
|*interpolate*     | boolean    | true           | Set to false to disable interpolation between colours, nearest colour will always be applied|
|*colours*         | colours    | []             | Colour list (or string), see [Colour map lists] for more information|
|*range*           | real[2]    | [0.0,0.0]      | Fixed scale range, default is to automatically calculate range based on data min/max|
|*locked*          | boolean    | false          | Set to true to lock colourmap ranges to current values|

### global

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*title*           | string     | ""             | Title to display at top centre of view|

### view

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*zoomstep*        | integer    | -1             | When to apply camera auto-zoom to fit model to window, -1=never, 0=first timestep only, 1=every timestep|
|*margin*          | real       | 0.025          | Margin in pixels (when >= 1) or ratio of viewport width (when < 1.0) around edges of model when to applying camera auto-zoom|

### global

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*rulers*          | boolean    | false          | Draw rulers around object axes|
|*ruleraxes*       | string     | "xyz"          | Which figure axes to draw rulers beside (xyzXYZ) lowercase = min, capital = max |
|*rulerticks*      | integer    | 5              | Number of tick marks to display on rulers|
|*rulerformat*     | string     | "%-10.3f"      | Format specifier for ruler tick values, eg: %.3[f/e/g] standard, scientific, both|
|*rulerlabels*     | string[][] | []             | Tick labels to display on rulers, 2d array, one dimension per model axis, replaces rulerticks. If values are numeric, will define the position value, otherwise define the label only.|
|*rulerwidth*      | real       | 1.5            | Width of ruler lines|
|*border*          | integer    | 1.0            | Border width around model boundary, 0=disabled|
|*fillborder*      | boolean    | false          | Draw filled background box around model boundary|
|*bordercolour*    | colour     | "grey"         | Colour of model boundary border|
|*axis*            | boolean    | true           | Draw X/Y/Z legend showing model axes orientation|
|*axislength*      | real       | 0.1            | Axis legend scaling factor|
|*axisbox*         | real[4]    | [0,0,0,0]      | Custom dimensions of viewport for drawing the axis (x, y, width, height) proportional to main viewport size|

### view

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*rotate*          | quaternion | [0.0,0.0,0.0,1.0] | Camera rotation quaternion [x,y,z,w]|
|*xyzrotate*       | real[3]    | [0.0,0.0,0.0]  | Camera rotation as Euler angles [x,y,z] - output only|
|*translate*       | real[3]    | [0.0,0.0,0.0]  | Camera translation [x,y,z]|
|*focus*           | real[3]    | [0.0,0.0,0.0]  | Camera focal point [x,y,z]|
|*scale*           | real[3]    | [1.0,1.0,1.0]  | Global model scaling factors [x,y,z]|

### global

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*min*             | real[3]    | [0,0,0]        | Global model minimum bounds [x,y,z]|
|*max*             | real[3]    | [0,0,0]        | Global model maximum bounds [x,y,z]|

### view

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*near*            | real       | 0.0            | Near clipping plane position, adjusts where geometry close to the camera is clipped|
|*far*             | real       | 0.0            | Far clip plane position, adjusts where far geometry is clipped|
|*aperture*        | real       | 45.0           | Aperture or Field-Of-View in degrees|
|*orthographic*    | boolean    | false          | Enable to switch to an orthographic projection instead of the default perspective projection|
|*coordsystem*     | integer    | 1              | Set to determine coordinate system, 1=Right-handed (OpenGL default) -1=Left-handed|
|*follow*          | boolean    | false          | Enable to follow the model bounding box centre with camera as it changes|

### global

| Property         | Type       | Default        | Description                               |
| ---------------- | ---------- | -------------- | ----------------------------------------- |
|*quality*         | integer    | 2              | Read only: Over-sample antialiasing level, for off-screen rendering|
|*bounds*          | real[][]   | []             | Read only bounding box (min/max)|
|*caption*         | string     | "default"      | Title for caption area and image output filenames|
|*resolution*      | integer[2] | [1024,768]     | Window resolution X,Y|
|*antialias*       | boolean    | true           | Enable multisample anti-aliasing, only works with interactive viewing|
|*fps*             | boolean    | false          | Turn on to display FPS count|
|*filestep*        | boolean    | false          | Turn on to automatically add and switch to a new timestep after loading a data file|
|*hideall*         | boolean    | false          | Turn on to set initial state of all loaded objects to hidden|
|*background*      | colour     | [0,0,0,255]    | Background colour RGB(A)|
|*alpha*           | real [0,1] | 1.0            | Global opacity multiplier where 0 is transparent and 1 is opaque, this is combined with "opacity" prop|
|*noload*          | boolean    | false          | Disables initial loading of object data from database, only object names loaded, use the "load" command to subsequently load selected object data|
|*merge*           | boolean    | false          | Enable to load subsequent databases into the current model, if disabled then each database is loaded into a new model|
|*pngalpha*        | boolean    | false          | Enable transparent png output|
|*swapyz*          | boolean    | false          | Enable imported model y/z axis swap|
|*trisplit*        | integer    | 0              | Imported model triangle subdivision level. Can also be set to 1 to force vertex normals to be recalculated by ignoring any present in the loaded model data.|
|*globalcam*       | boolean    | false          | Enable global camera for all models (default is separate cam for each)|
|*vectorfont*      | boolean    | false          | Always use vector font regardless of individual object properties|
|*volchannels*     | integer    | 1              | Volume rendering output channels 1 (luminance) 3/4 (rgba)|
|*volres*          | integer[3] | [256,256,256]  | Volume rendering data voxel resolution X Y Z|
|*volmin*          | real[3]    | [0.0,0.0,0.0]  | Volume rendering min bound X Y Z|
|*volmax*          | real[3]    | [1.0,1.0,1.0]  | Volume rendering max bound X Y Z|
|*volsubsample*    | int[3]     | [1,1,1]        | Volume rendering subsampling factor X Y Z|
|*slicevolumes*    | boolean    | false          | Convert full volume data sets to slices (allows cropping and sub-sampling)|
|*slicedump*       | boolean    | false          | Export full volume data sets to slices|
|*pointsubsample*  | integer    | 0              | Point render sub-sampling factor|
|*pointmaxcount*   | integer    | 0              | Point render maximum count before auto sub-sampling|
|*pointdistsample* | integer    | 0              | Point distance sub-sampling factor|
|*pointattribs*    | boolean    | true           | Point size/type attributes can be applied per object (requires more GPU ram)|
|*pointattenuate*  | boolean    | true           | Point distance size attenuation (points shrink when further from viewer ie: perspective)|
|*sort*            | boolean    | true           | Automatic depth sorting enabled|
|*cache*           | boolean    | false          | Cache all time varying data in ram on initial load|
|*gpucache*        | boolean    | false          | Cache timestep varying data on gpu as well as ram (only if model size permits)|
|*clearstep*       | boolean    | false          | Clear all time varying data from previous step on loading another|
|*timestep*        | integer    | -1             | Holds the current model timestep, read only, -1 indicates no time varying data loaded|
|*data*            | dict       | null           | Holds a dictionary of data sets in the current model by label, read only|
|*colourtable*     | dict       | {"aliceblue":"rgba(240, 248, 255)","antiquewhite":"rgba(250, 235, 215)","antiquewhite1":"rgba(255, 239, 219)","antiquewhite2":"rgba(238, 223, 204)","antiquewhite3":"rgba(205, 192, 176)","antiquewhite4":"rgba(139, 131, 120)","aquamarine":"rgba(127, 255, 212)","aquamarine1":"rgba(127, 255, 212)","aquamarine2":"rgba(118, 238, 198)","aquamarine3":"rgba(102, 205, 170)","aquamarine4":"rgba(69, 139, 116)","azure":"rgba(240, 255, 255)","azure1":"rgba(240, 255, 255)","azure2":"rgba(224, 238, 238)","azure3":"rgba(193, 205, 205)","azure4":"rgba(131, 139, 139)","beige":"rgba(245, 245, 220)","bisque":"rgba(255, 228, 196)","bisque1":"rgba(255, 228, 196)","bisque2":"rgba(238, 213, 183)","bisque3":"rgba(205, 183, 158)","bisque4":"rgba(139, 125, 107)","black":"rgba(0, 0, 0)","blanchedalmond":"rgba(255, 235, 205)","blue":"rgba(0, 0, 255)","blue1":"rgba(0, 0, 255)","blue2":"rgba(0, 0, 238)","blue3":"rgba(0, 0, 205)","blue4":"rgba(0, 0, 139)","blueviolet":"rgba(138, 43, 226)","brown":"rgba(165, 42, 42)","brown1":"rgba(255, 64, 64)","brown2":"rgba(238, 59, 59)","brown3":"rgba(205, 51, 51)","brown4":"rgba(139, 35, 35)","burlywood":"rgba(222, 184, 135)","burlywood1":"rgba(255, 211, 155)","burlywood2":"rgba(238, 197, 145)","burlywood3":"rgba(205, 170, 125)","burlywood4":"rgba(139, 115, 85)","cadetblue":"rgba(95, 158, 160)","cadetblue1":"rgba(152, 245, 255)","cadetblue2":"rgba(142, 229, 238)","cadetblue3":"rgba(122, 197, 205)","cadetblue4":"rgba(83, 134, 139)","chartreuse":"rgba(127, 255, 0)","chartreuse1":"rgba(127, 255, 0)","chartreuse2":"rgba(118, 238, 0)","chartreuse3":"rgba(102, 205, 0)","chartreuse4":"rgba(69, 139, 0)","chocolate":"rgba(210, 105, 30)","chocolate1":"rgba(255, 127, 36)","chocolate2":"rgba(238, 118, 33)","chocolate3":"rgba(205, 102, 29)","chocolate4":"rgba(139, 69, 19)","coral":"rgba(255, 127, 80)","coral1":"rgba(255, 114, 86)","coral2":"rgba(238, 106, 80)","coral3":"rgba(205, 91, 69)","coral4":"rgba(139, 62, 47)","cornflowerblue":"rgba(100, 149, 237)","cornsilk":"rgba(255, 248, 220)","cornsilk1":"rgba(255, 248, 220)","cornsilk2":"rgba(238, 232, 205)","cornsilk3":"rgba(205, 200, 177)","cornsilk4":"rgba(139, 136, 120)","cyan":"rgba(0, 255, 255)","cyan1":"rgba(0, 255, 255)","cyan2":"rgba(0, 238, 238)","cyan3":"rgba(0, 205, 205)","cyan4":"rgba(0, 139, 139)","darkblue":"rgba(0, 0, 139)","darkcyan":"rgba(0, 139, 139)","darkgoldenrod":"rgba(184, 134, 11)","darkgoldenrod1":"rgba(255, 185, 15)","darkgoldenrod2":"rgba(238, 173, 14)","darkgoldenrod3":"rgba(205, 149, 12)","darkgoldenrod4":"rgba(139, 101, 8)","darkgray":"rgba(169, 169, 169)","darkgreen":"rgba(0, 100, 0)","darkgrey":"rgba(169, 169, 169)","darkkhaki":"rgba(189, 183, 107)","darkmagenta":"rgba(139, 0, 139)","darkolivegreen":"rgba(85, 107, 47)","darkolivegreen1":"rgba(202, 255, 112)","darkolivegreen2":"rgba(188, 238, 104)","darkolivegreen3":"rgba(162, 205, 90)","darkolivegreen4":"rgba(110, 139, 61)","darkorange":"rgba(255, 140, 0)","darkorange1":"rgba(255, 127, 0)","darkorange2":"rgba(238, 118, 0)","darkorange3":"rgba(205, 102, 0)","darkorange4":"rgba(139, 69, 0)","darkorchid":"rgba(153, 50, 204)","darkorchid1":"rgba(191, 62, 255)","darkorchid2":"rgba(178, 58, 238)","darkorchid3":"rgba(154, 50, 205)","darkorchid4":"rgba(104, 34, 139)","darkred":"rgba(139, 0, 0)","darksalmon":"rgba(233, 150, 122)","darkseagreen":"rgba(143, 188, 143)","darkseagreen1":"rgba(193, 255, 193)","darkseagreen2":"rgba(180, 238, 180)","darkseagreen3":"rgba(155, 205, 155)","darkseagreen4":"rgba(105, 139, 105)","darkslateblue":"rgba(72, 61, 139)","darkslategray":"rgba(47, 79, 79)","darkslategray1":"rgba(151, 255, 255)","darkslategray2":"rgba(141, 238, 238)","darkslategray3":"rgba(121, 205, 205)","darkslategray4":"rgba(82, 139, 139)","darkslategrey":"rgba(47, 79, 79)","darkturquoise":"rgba(0, 206, 209)","darkviolet":"rgba(148, 0, 211)","deeppink":"rgba(255, 20, 147)","deeppink1":"rgba(255, 20, 147)","deeppink2":"rgba(238, 18, 137)","deeppink3":"rgba(205, 16, 118)","deeppink4":"rgba(139, 10, 80)","deepskyblue":"rgba(0, 191, 255)","deepskyblue1":"rgba(0, 191, 255)","deepskyblue2":"rgba(0, 178, 238)","deepskyblue3":"rgba(0, 154, 205)","deepskyblue4":"rgba(0, 104, 139)","dimgray":"rgba(105, 105, 105)","dimgrey":"rgba(105, 105, 105)","dodgerblue":"rgba(30, 144, 255)","dodgerblue1":"rgba(30, 144, 255)","dodgerblue2":"rgba(28, 134, 238)","dodgerblue3":"rgba(24, 116, 205)","dodgerblue4":"rgba(16, 78, 139)","firebrick":"rgba(178, 34, 34)","firebrick1":"rgba(255, 48, 48)","firebrick2":"rgba(238, 44, 44)","firebrick3":"rgba(205, 38, 38)","firebrick4":"rgba(139, 26, 26)","floralwhite":"rgba(255, 250, 240)","forestgreen":"rgba(34, 139, 34)","gainsboro":"rgba(220, 220, 220)","ghostwhite":"rgba(248, 248, 255)","gold":"rgba(255, 215, 0)","gold1":"rgba(255, 215, 0)","gold2":"rgba(238, 201, 0)","gold3":"rgba(205, 173, 0)","gold4":"rgba(139, 117, 0)","goldenrod":"rgba(218, 165, 32)","goldenrod1":"rgba(255, 193, 37)","goldenrod2":"rgba(238, 180, 34)","goldenrod3":"rgba(205, 155, 29)","goldenrod4":"rgba(139, 105, 20)","gray":"rgba(190, 190, 190)","green":"rgba(0, 255, 0)","green1":"rgba(0, 255, 0)","green2":"rgba(0, 238, 0)","green3":"rgba(0, 205, 0)","green4":"rgba(0, 139, 0)","greenyellow":"rgba(173, 255, 47)","grey":"rgba(190, 190, 190)","grey10":"rgba(26, 26, 26)","grey20":"rgba(51, 51, 51)","grey30":"rgba(77, 77, 77)","grey40":"rgba(102, 102, 102)","grey50":"rgba(127, 127, 127)","grey60":"rgba(153, 153, 153)","grey70":"rgba(179, 179, 179)","grey80":"rgba(204, 204, 204)","grey90":"rgba(229, 229, 229)","honeydew":"rgba(240, 255, 240)","honeydew1":"rgba(240, 255, 240)","honeydew2":"rgba(224, 238, 224)","honeydew3":"rgba(193, 205, 193)","honeydew4":"rgba(131, 139, 131)","hotpink":"rgba(255, 105, 180)","hotpink1":"rgba(255, 110, 180)","hotpink2":"rgba(238, 106, 167)","hotpink3":"rgba(205, 96, 144)","hotpink4":"rgba(139, 58, 98)","indianred":"rgba(205, 92, 92)","indianred1":"rgba(255, 106, 106)","indianred2":"rgba(238, 99, 99)","indianred3":"rgba(205, 85, 85)","indianred4":"rgba(139, 58, 58)","ivory":"rgba(255, 255, 240)","ivory1":"rgba(255, 255, 240)","ivory2":"rgba(238, 238, 224)","ivory3":"rgba(205, 205, 193)","ivory4":"rgba(139, 139, 131)","khaki":"rgba(240, 230, 140)","khaki1":"rgba(255, 246, 143)","khaki2":"rgba(238, 230, 133)","khaki3":"rgba(205, 198, 115)","khaki4":"rgba(139, 134, 78)","lavender":"rgba(230, 230, 250)","lavenderblush":"rgba(255, 240, 245)","lavenderblush1":"rgba(255, 240, 245)","lavenderblush2":"rgba(238, 224, 229)","lavenderblush3":"rgba(205, 193, 197)","lavenderblush4":"rgba(139, 131, 134)","lawngreen":"rgba(124, 252, 0)","lemonchiffon":"rgba(255, 250, 205)","lemonchiffon1":"rgba(255, 250, 205)","lemonchiffon2":"rgba(238, 233, 191)","lemonchiffon3":"rgba(205, 201, 165)","lemonchiffon4":"rgba(139, 137, 112)","lightblue":"rgba(173, 216, 230)","lightblue1":"rgba(191, 239, 255)","lightblue2":"rgba(178, 223, 238)","lightblue3":"rgba(154, 192, 205)","lightblue4":"rgba(104, 131, 139)","lightcoral":"rgba(240, 128, 128)","lightcyan":"rgba(224, 255, 255)","lightcyan1":"rgba(224, 255, 255)","lightcyan2":"rgba(209, 238, 238)","lightcyan3":"rgba(180, 205, 205)","lightcyan4":"rgba(122, 139, 139)","lightgoldenrod":"rgba(238, 221, 130)","lightgoldenrod1":"rgba(255, 236, 139)","lightgoldenrod2":"rgba(238, 220, 130)","lightgoldenrod3":"rgba(205, 190, 112)","lightgoldenrod4":"rgba(139, 129, 76)","lightgoldenrodyellow":"rgba(250, 250, 210)","lightgray":"rgba(211, 211, 211)","lightgreen":"rgba(144, 238, 144)","lightgrey":"rgba(211, 211, 211)","lightpink":"rgba(255, 182, 193)","lightpink1":"rgba(255, 174, 185)","lightpink2":"rgba(238, 162, 173)","lightpink3":"rgba(205, 140, 149)","lightpink4":"rgba(139, 95, 101)","lightsalmon":"rgba(255, 160, 122)","lightsalmon1":"rgba(255, 160, 122)","lightsalmon2":"rgba(238, 149, 114)","lightsalmon3":"rgba(205, 129, 98)","lightsalmon4":"rgba(139, 87, 66)","lightseagreen":"rgba(32, 178, 170)","lightskyblue":"rgba(135, 206, 250)","lightskyblue1":"rgba(176, 226, 255)","lightskyblue2":"rgba(164, 211, 238)","lightskyblue3":"rgba(141, 182, 205)","lightskyblue4":"rgba(96, 123, 139)","lightslateblue":"rgba(132, 112, 255)","lightslategray":"rgba(119, 136, 153)","lightslategrey":"rgba(119, 136, 153)","lightsteelblue":"rgba(176, 196, 222)","lightsteelblue1":"rgba(202, 225, 255)","lightsteelblue2":"rgba(188, 210, 238)","lightsteelblue3":"rgba(162, 181, 205)","lightsteelblue4":"rgba(110, 123, 139)","lightyellow":"rgba(255, 255, 224)","lightyellow1":"rgba(255, 255, 224)","lightyellow2":"rgba(238, 238, 209)","lightyellow3":"rgba(205, 205, 180)","lightyellow4":"rgba(139, 139, 122)","limegreen":"rgba(50, 205, 50)","linen":"rgba(250, 240, 230)","magenta":"rgba(255, 0, 255)","magenta1":"rgba(255, 0, 255)","magenta2":"rgba(238, 0, 238)","magenta3":"rgba(205, 0, 205)","magenta4":"rgba(139, 0, 139)","maroon":"rgba(176, 48, 96)","maroon1":"rgba(255, 52, 179)","maroon2":"rgba(238, 48, 167)","maroon3":"rgba(205, 41, 144)","maroon4":"rgba(139, 28, 98)","mediumaquamarine":"rgba(102, 205, 170)","mediumblue":"rgba(0, 0, 205)","mediumorchid":"rgba(186, 85, 211)","mediumorchid1":"rgba(224, 102, 255)","mediumorchid2":"rgba(209, 95, 238)","mediumorchid3":"rgba(180, 82, 205)","mediumorchid4":"rgba(122, 55, 139)","mediumpurple":"rgba(147, 112, 219)","mediumpurple1":"rgba(171, 130, 255)","mediumpurple2":"rgba(159, 121, 238)","mediumpurple3":"rgba(137, 104, 205)","mediumpurple4":"rgba(93, 71, 139)","mediumseagreen":"rgba(60, 179, 113)","mediumslateblue":"rgba(123, 104, 238)","mediumspringgreen":"rgba(0, 250, 154)","mediumturquoise":"rgba(72, 209, 204)","mediumvioletred":"rgba(199, 21, 133)","midnightblue":"rgba(25, 25, 112)","mintcream":"rgba(245, 255, 250)","mistyrose":"rgba(255, 228, 225)","mistyrose1":"rgba(255, 228, 225)","mistyrose2":"rgba(238, 213, 210)","mistyrose3":"rgba(205, 183, 181)","mistyrose4":"rgba(139, 125, 123)","moccasin":"rgba(255, 228, 181)","navajowhite":"rgba(255, 222, 173)","navajowhite1":"rgba(255, 222, 173)","navajowhite2":"rgba(238, 207, 161)","navajowhite3":"rgba(205, 179, 139)","navajowhite4":"rgba(139, 121, 94)","navy":"rgba(0, 0, 128)","navyblue":"rgba(0, 0, 128)","oldlace":"rgba(253, 245, 230)","olivedrab":"rgba(107, 142, 35)","olivedrab1":"rgba(192, 255, 62)","olivedrab2":"rgba(179, 238, 58)","olivedrab3":"rgba(154, 205, 50)","olivedrab4":"rgba(105, 139, 34)","orange":"rgba(255, 165, 0)","orange1":"rgba(255, 165, 0)","orange2":"rgba(238, 154, 0)","orange3":"rgba(205, 133, 0)","orange4":"rgba(139, 90, 0)","orangered":"rgba(255, 69, 0)","orangered1":"rgba(255, 69, 0)","orangered2":"rgba(238, 64, 0)","orangered3":"rgba(205, 55, 0)","orangered4":"rgba(139, 37, 0)","orchid":"rgba(218, 112, 214)","orchid1":"rgba(255, 131, 250)","orchid2":"rgba(238, 122, 233)","orchid3":"rgba(205, 105, 201)","orchid4":"rgba(139, 71, 137)","palegoldenrod":"rgba(238, 232, 170)","palegreen":"rgba(152, 251, 152)","palegreen1":"rgba(154, 255, 154)","palegreen2":"rgba(144, 238, 144)","palegreen3":"rgba(124, 205, 124)","palegreen4":"rgba(84, 139, 84)","paleturquoise":"rgba(175, 238, 238)","paleturquoise1":"rgba(187, 255, 255)","paleturquoise2":"rgba(174, 238, 238)","paleturquoise3":"rgba(150, 205, 205)","paleturquoise4":"rgba(102, 139, 139)","palevioletred":"rgba(219, 112, 147)","palevioletred1":"rgba(255, 130, 171)","palevioletred2":"rgba(238, 121, 159)","palevioletred3":"rgba(205, 104, 137)","palevioletred4":"rgba(139, 71, 93)","papayawhip":"rgba(255, 239, 213)","peachpuff":"rgba(255, 218, 185)","peachpuff1":"rgba(255, 218, 185)","peachpuff2":"rgba(238, 203, 173)","peachpuff3":"rgba(205, 175, 149)","peachpuff4":"rgba(139, 119, 101)","peru":"rgba(205, 133, 63)","pink":"rgba(255, 192, 203)","pink1":"rgba(255, 181, 197)","pink2":"rgba(238, 169, 184)","pink3":"rgba(205, 145, 158)","pink4":"rgba(139, 99, 108)","plum":"rgba(221, 160, 221)","plum1":"rgba(255, 187, 255)","plum2":"rgba(238, 174, 238)","plum3":"rgba(205, 150, 205)","plum4":"rgba(139, 102, 139)","powderblue":"rgba(176, 224, 230)","purple":"rgba(160, 32, 240)","purple1":"rgba(155, 48, 255)","purple2":"rgba(145, 44, 238)","purple3":"rgba(125, 38, 205)","purple4":"rgba(85, 26, 139)","red":"rgba(255, 0, 0)","red1":"rgba(255, 0, 0)","red2":"rgba(238, 0, 0)","red3":"rgba(205, 0, 0)","red4":"rgba(139, 0, 0)","rosybrown":"rgba(188, 143, 143)","rosybrown1":"rgba(255, 193, 193)","rosybrown2":"rgba(238, 180, 180)","rosybrown3":"rgba(205, 155, 155)","rosybrown4":"rgba(139, 105, 105)","royalblue":"rgba(65, 105, 225)","royalblue1":"rgba(72, 118, 255)","royalblue2":"rgba(67, 110, 238)","royalblue3":"rgba(58, 95, 205)","royalblue4":"rgba(39, 64, 139)","saddlebrown":"rgba(139, 69, 19)","salmon":"rgba(250, 128, 114)","salmon1":"rgba(255, 140, 105)","salmon2":"rgba(238, 130, 98)","salmon3":"rgba(205, 112, 84)","salmon4":"rgba(139, 76, 57)","sandybrown":"rgba(244, 164, 96)","seagreen":"rgba(46, 139, 87)","seagreen1":"rgba(84, 255, 159)","seagreen2":"rgba(78, 238, 148)","seagreen3":"rgba(67, 205, 128)","seagreen4":"rgba(46, 139, 87)","seashell":"rgba(255, 245, 238)","seashell1":"rgba(255, 245, 238)","seashell2":"rgba(238, 229, 222)","seashell3":"rgba(205, 197, 191)","seashell4":"rgba(139, 134, 130)","sienna":"rgba(160, 82, 45)","sienna1":"rgba(255, 130, 71)","sienna2":"rgba(238, 121, 66)","sienna3":"rgba(205, 104, 57)","sienna4":"rgba(139, 71, 38)","skyblue":"rgba(135, 206, 235)","skyblue1":"rgba(135, 206, 255)","skyblue2":"rgba(126, 192, 238)","skyblue3":"rgba(108, 166, 205)","skyblue4":"rgba(74, 112, 139)","slateblue":"rgba(106, 90, 205)","slateblue1":"rgba(131, 111, 255)","slateblue2":"rgba(122, 103, 238)","slateblue3":"rgba(105, 89, 205)","slateblue4":"rgba(71, 60, 139)","slategray":"rgba(112, 128, 144)","slategray1":"rgba(198, 226, 255)","slategray2":"rgba(185, 211, 238)","slategray3":"rgba(159, 182, 205)","slategray4":"rgba(108, 123, 139)","slategrey":"rgba(112, 128, 144)","snow":"rgba(255, 250, 250)","snow1":"rgba(255, 250, 250)","snow2":"rgba(238, 233, 233)","snow3":"rgba(205, 201, 201)","snow4":"rgba(139, 137, 137)","springgreen":"rgba(0, 255, 127)","springgreen1":"rgba(0, 255, 127)","springgreen2":"rgba(0, 238, 118)","springgreen3":"rgba(0, 205, 102)","springgreen4":"rgba(0, 139, 69)","steelblue":"rgba(70, 130, 180)","steelblue1":"rgba(99, 184, 255)","steelblue2":"rgba(92, 172, 238)","steelblue3":"rgba(79, 148, 205)","steelblue4":"rgba(54, 100, 139)","tan":"rgba(210, 180, 140)","tan1":"rgba(255, 165, 79)","tan2":"rgba(238, 154, 73)","tan3":"rgba(205, 133, 63)","tan4":"rgba(139, 90, 43)","thistle":"rgba(216, 191, 216)","thistle1":"rgba(255, 225, 255)","thistle2":"rgba(238, 210, 238)","thistle3":"rgba(205, 181, 205)","thistle4":"rgba(139, 123, 139)","tomato":"rgba(255, 99, 71)","tomato1":"rgba(255, 99, 71)","tomato2":"rgba(238, 92, 66)","tomato3":"rgba(205, 79, 57)","tomato4":"rgba(139, 54, 38)","turquoise":"rgba(64, 224, 208)","turquoise1":"rgba(0, 245, 255)","turquoise2":"rgba(0, 229, 238)","turquoise3":"rgba(0, 197, 205)","turquoise4":"rgba(0, 134, 139)","violet":"rgba(238, 130, 238)","violetred":"rgba(208, 32, 144)","violetred1":"rgba(255, 62, 150)","violetred2":"rgba(238, 58, 140)","violetred3":"rgba(205, 50, 120)","violetred4":"rgba(139, 34, 82)","wheat":"rgba(245, 222, 179)","wheat1":"rgba(255, 231, 186)","wheat2":"rgba(238, 216, 174)","wheat3":"rgba(205, 186, 150)","wheat4":"rgba(139, 126, 102)","white":"rgba(255, 255, 255)","whitesmoke":"rgba(245, 245, 245)","yellow":"rgba(255, 255, 0)","yellow1":"rgba(255, 255, 0)","yellow2":"rgba(238, 238, 0)","yellow3":"rgba(205, 205, 0)","yellow4":"rgba(139, 139, 0)","yellowgreen":"rgba(154, 205, 50)"} | Holds a dictionary of colour name / value mappings, read only|
