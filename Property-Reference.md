
##Setting properties


Properties can be changed by entering the property name followed by = then the desired value

If an object is selected the property is applied to that object

    select myobj

    opacity=0.5

Otherwise, if property is applicable to the current view/camera it is applied to it, if not then the global property is set.

    border=0    #Applies to view, disabling border

    opacity=0.7 #Applies global default opacity

Numerical properties can be incremented or decremented as follows:

    pointsize+=1

    opacity-=0.1

Boolean properties can be set to 1/0 or true/false

Colour properties can be specified by html style strings, [X11 colour names](https://en.wikipedia.org/wiki/X11_color_names#Color_name_chart) or json RGBA arrays

    colour=#ff0000

    colour=red

    colour=rgba(255,0,0,1)

    colour=[1,0,0,1]

##Property reference

**name**
*Applies to: object* :  
type: string, default:  ""  
Name of object  

**visible**
*Applies to: object* :  
type: boolean, default:  true  
Set to false to hide object  

**static**
*Applies to: object* :  
type: boolean, default:  false  
Set to true if object remains static regardless of timestep  

**lit**
*Applies to: object* :  
type: boolean, default:  true  
Apply lighting to object  

**cullface**
*Applies to: object* :  
type: boolean, default:  false  
Cull back facing polygons of object surfaces  

**wireframe**
*Applies to: object* :  
type: boolean, default:  false  
Render object surfaces as wireframe  

**flat**
*Applies to: object* :  
type: boolean, default:  false  
Renders surfaces as flat shaded, lines/vectors as 2d, faster but no 3d or lighting  

**depthtest**
*Applies to: object* :  
type: boolean, default:  true  
Set to false to disable depth test when drawing object so always drawn regardless of 3d position  

**colourmap**
*Applies to: object* :  
type: integer, default:  -1  
id of the colourmap used  

**opacity**
*Applies to: object* :  
type: real [0,1], default:  1.0  
Opacity of object where 0 is transparent and 1 is opaque  

**brightness**
*Applies to: object* :  
type: real [-1,1], default:  0.0  
Brightness of object from -1 (full dark) to 0 (default) to 1 (full light)  

**contrast**
*Applies to: object* :  
type: real [0,2], default:  1.0  
Contrast of object from 0 (none, grey) to 2 (max)  

**saturation**
*Applies to: object* :  
type: real [0,2], default:  1.0  
Saturation of object from 0 (greyscale) to 2 (fully saturated)  

**ambient**
*Applies to: object* :  
type: real [0,1], default:  0.4  
Ambient lighting level (background constant light)  

**diffuse**
*Applies to: object* :  
type: real [0,1], default:  0.8  
Diffuse lighting level (shading light/dark)  

**specular**
*Applies to: object* :  
type: real [0,1], default:  0.0  
Sepcular highlight lighting level (spot highlights)  

**clip**
*Applies to: object* :  
type: boolean, default:  true  
Allow object to be clipped  

**xmin**
*Applies to: object* :  
type: real [0,1], default:  -FLT_MAX  
Object clipping, minimum x  

**ymin**
*Applies to: object* :  
type: real [0,1], default:  -FLT_MAX  
Object clipping, maximum x  

**zmin**
*Applies to: object* :  
type: real [0,1], default:  -FLT_MAX  
Object clipping, minimum y  

**xmax**
*Applies to: object* :  
type: real [0,1], default:  FLT_MAX  
Object clipping, maximum y  

**ymax**
*Applies to: object* :  
type: real [0,1], default:  FLT_MAX  
Object clipping, minimum z  

**zmax**
*Applies to: object* :  
type: real [0,1], default:  FLT_MAX  
Object clipping, maximum z  

**glyphs**
*Applies to: object* :  
type: integer [0,n], default:  2  
Glyph quality 0=none, 1=low, higher=increasing triangulation detail (arrows/shapes etc)  

**scaling**
*Applies to: object* :  
type: real, default:  1.0  
Object scaling factor  

**texturefile**
*Applies to: object* :  
type: string, default:  ""  
External texture image file path to load and apply to surface or points  

**colourby**
*Applies to: object* :  
type: integer [0,n], default:  0  
Index of data set to colour object by (requires colour map)  

**colourbar**
*Applies to: colourbar* :  
type: boolean, default:  false  
Indicates object is a colourbar  

**position**
*Applies to: colourbar* :  
type: integer, default:  0  
Align position of colour bar, 1=towards left/bottom, 0=centre, -1=towards right/top  

**align**
*Applies to: colourbar* :  
type: string, default:  "bottom"  
Alignment of colour bar to screen edge, top/bottom/left/right  

**lengthfactor**
*Applies to: colourbar* :  
type: real [0,1], default:  0.8  
Length of colour bar as ratio of screen width or height  

**width**
*Applies to: colourbar* :  
type: integer, default:  10  
Width of colour bar in pixels  

**font**
*Applies to: object/colourbar/view* :  
type: string, default:  "vector"  
Font typeface vector/small/fixed/sans/serif  

**fontscale**
*Applies to: object/colourbar/view* :  
type: real, default:  1.0  
Font scaling, note that only the vector font scales well  

**limit**
*Applies to: object(line)* :  
type: real, default:  0  
Line length limit, can be used to skip drawing line segments that cross periodic boundary  

**link**
*Applies to: object(line)* :  
type: boolean, default:  false  
To chain line vertices into longer lines set to true  

**scalelines**
*Applies to: object(line)* :  
type: real, default:  1.0  
Line scaling multiplier, applies to all line objects  

**linewidth**
*Applies to: object(line)* :  
type: real, default:  1.0  
Line width scaling  

**tubes**
*Applies to: object(line)* :  
type: boolean, default:  false  
Draw lines as 3D tubes  

**pointsize**
*Applies to: object(point)* :  
type: real, default:  1.0  
Point size scaling  

**pointtype**
*Applies to: object(point)* :  
type: integer/string, default:  1  
Point type 0/blur, 1/smooth, 2/sphere, 3/shiny, 4/flat  

**scalepoints**
*Applies to: object(point)* :  
type: real, default:  1.0  
Point scaling multiplier, applies to all points objects  

**opaque**
*Applies to: object(surface)* :  
type: boolean, default:  false  
If opaque flag is set skips depth sorting step and allows individual surface properties to be applied  

**power**
*Applies to: object(volume)* :  
type: real, default:  1.0  
Power used when applying transfer function, 1.0=linear mapping  

**samples**
*Applies to: object(volume)* :  
type: integer, default:  256  
Number of samples to take per ray cast, higher = better quality, slower  

**density**
*Applies to: object(volume)* :  
type: real, default:  5.0  
Density multiplier for volume data  

**isovalue**
*Applies to: object(volume)* :  
type: real, default:  0.0  
Isovalue for dynamic isosurface  

**colour**
*Applies to: object(volume)* :  
type: colour, default:  {220, 220, 200, 255}  
RGBA colour for isosurface  

**isoalpha**
*Applies to: object(volume)* :  
type: real [0,1], default:  1.0  
Transparency value for isosurface  

**isosmooth**
*Applies to: object(volume)* :  
type: real, default:  0.1  
Isosurface smoothing factor for normal calculation  

**isowalls**
*Applies to: object(volume)* :  
type: boolean, default:  true  
Connect isosurface enclosed area with walls  

**tricubicfilter**
*Applies to: object(volume)* :  
type: boolean, default:  false  
Apply a tricubic filter for increased smoothness  

**dminclip**
*Applies to: object(volume)* :  
type: real, default:  0.0  
Minimum density value to map, lower discarded  

**dmaxclip**
*Applies to: object(volume)* :  
type: real, default:  1.0  
Maximum density value to map, higher discarded  

**arrowhead**
*Applies to: object(vector)* :  
type: real, default:  2.0  
Arrow head size as a multiple of width  

**scalevectors**
*Applies to: object(vector)* :  
type: real, default:  1.0  
Vector scaling multiplier, applies to all vector objects  

**radius**
*Applies to: object(vector)* :  
type: real, default:  0.0  
Arrow fixed shaft radius, default is to calculate proportional to length  

**steps**
*Applies to: object(tracer)* :  
type: integer, default:  0  
Number of time steps to trace particle path  

**taper**
*Applies to: object(tracer)* :  
type: boolean, default:  true  
Taper width of tracer arrow up as we get closer to current timestep  

**fade**
*Applies to: object(tracer)* :  
type: boolean, default:  false  
Fade opacity of tracer arrow in from transparent as we get closer to current timestep  

**scaletracers**
*Applies to: object(tracer)* :  
type: real, default:  1.0  
Tracer scaling multiplier, applies to all tracer objects  

**width**
*Applies to: object(shape)* :  
type: real, default:  FLT_MIN  
Shape width scaling factor  

**height**
*Applies to: object(shape)* :  
type: real, default:  FLT_MIN  
Shape height scaling factor  

**length**
*Applies to: object(shape)* :  
type: real, default:  FLT_MIN  
Shape length scaling factor  

**shape**
*Applies to: object(shape)* :  
type: integer, default:  0  
Shape type: 0=ellipsoid, 1=cuboid  

**scaleshapes**
*Applies to: object(shape)* :  
type: real, default:  1.0  
Shape scaling multiplier, applies to all shape objects  

**ticks**
*Applies to: colourbar* :  
type: integer, default:  0  
Number of additional tick marks to draw besides start and end  

**printticks**
*Applies to: colourbar* :  
type: boolean, default:  true  
Set to false to disable drawing of tick values  

**units**
*Applies to: colourbar* :  
type: string, default:  ""  
Units to print with tick values  

**scientific**
*Applies to: colourbar* :  
type: boolean, default:  false  
Set to true to use scientific exponential notation for tick values  

**precision**
*Applies to: colourbar* :  
type: integer, default:  2  
Number of significant decimal digits to show  

**scalevalue**
*Applies to: colourbar* :  
type: real, default:  1.0  
Multiplier to scale tick values  

**border**
*Applies to: colourbar* :  
type: integer, default:  1.0  
Border width to draw around colour bar  

**log**
*Applies to: colourmap* :  
type: boolean, default:  false  
Set to true to use log scales  

**discrete**
*Applies to: colourmap* :  
type: boolean, default:  false  
Set to true to apply colours as discrete values rather than gradient  

**colours**
*Applies to: colourmap* :  
type: colours, default:  ""  
Colour list, see [Colour map lists] for more information  

**dynamic**
*Applies to: colourmap* :  
type: boolean, default:  true  
Automatically calculate colourmap min/max range based on available data range  

**title**
*Applies to: view* :  
type: string, default:  ""  
Title to display at top centre of view  

**zoomstep**
*Applies to: view* :  
type: integer, default:  -1  
When to apply camera auto-zoom to fit model to window, -1=never, 0=first timestep only, 1=every timestep  

**margin**
*Applies to: view* :  
type: integer, default:  20  
Margin in pixels to leave around edge of model when to applying camera auto-zoom  

**rulers**
*Applies to: view* :  
type: boolean, default:  false  
Draw rulers around object axes  

**rulerticks**
*Applies to: view* :  
type: integer, default:  5  
Number of tick marks to display on rulers  

**rulerwidth**
*Applies to: view* :  
type: real, default:  1.5  
Width of ruler lines  

**border**
*Applies to: view* :  
type: integer, default:  1.0  
Border width around model boundary, 0=disabled  

**fillborder**
*Applies to: view* :  
type: boolean, default:  false  
Draw filled background box around model boundary  

**bordercolour**
*Applies to: view* :  
type: colour, default:  "grey"  
Colour of model boundary border  

**axis**
*Applies to: view* :  
type: boolean, default:  true  
Draw X/Y/Z legend showing model axes orientation  

**axislength**
*Applies to: view* :  
type: real, default:  0.1  
Axis legend scaling factor  

**timestep**
*Applies to: view* :  
type: boolean, default:  false  
Draw a timestep label at top right of view - CURRENTLY NOT IMPLEMENTED  

**antialias**
*Applies to: view* :  
type: boolean, default:  true  
Enable multisample anti-aliasing, only works with interactive viewing  

**shift**
*Applies to: view* :  
type: integer, default:  0  
Apply a shift to object depth sort index by this amount multiplied by id, improves visualising objects drawn at same depth  

**rotate**
*Applies to: view* :  
type: real[4], default:  {0., 0., 0., 1.}  
Camera rotation quaternion [x,y,z,w]  

**translate**
*Applies to: view* :  
type: real[3], default:  {0., 0., 0.}  
Camera translation [x,y,z]  

**focus**
*Applies to: view* :  
type: real[3], default:  {0., 0., 0.}  
Camera focal point [x,y,z]  

**scale**
*Applies to: view* :  
type: real[3], default:  {1., 1., 1.}  
Global model scaling factors [x,y,z]  

**min**
*Applies to: view* :  
type: real[3], default:  {0., 0., 0.}  
Global model minimum bounds [x,y,z]  

**max**
*Applies to: view* :  
type: real[3], default:  {1., 1., 1.}  
Global model maximum bounds [x,y,z]  

**near**
*Applies to: view* :  
type: real, default:  0.1  
Near clipping plane position, adjusts where geometry close to the camera is clipped  

**far**
*Applies to: view* :  
type: real, default:  10.0  
Far clip plane position, adjusts where far geometry is clipped  

**orientation**
*Applies to: view* :  
type: integer, default:  1  
Set to determine coordinate system, 1=Right-handed (OpenGL default) -1=Left-handed  

**cachevolumes**
*Applies to: global* :  
type: boolean, default:  false  
Turn on to keep all volumes in GPU memory between timesteps  

**filestep**
*Applies to: global* :  
type: boolean, default:  false  
Turn on to automatically add and switch to a new timestep after loading a data file  

**hideall**
*Applies to: global* :  
type: boolean, default:  false  
Turn on to set initial state of all loaded objects to hidden  

