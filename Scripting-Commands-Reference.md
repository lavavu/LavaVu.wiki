
##Scripting command reference


###General commands:

~~~~~~~~~~~~~~~~~~~~~~~~
quit
~~~~~~~~~~~~~~~~~~~~~~~~
Quit the program
~~~~~~~~~~~~~~~~~~~~~~~~
repeat
~~~~~~~~~~~~~~~~~~~~~~~~
Repeat commands from history

Usage: repeat count

count (integer) : repeat the last entered command count times

Usage: repeat history count (animate)

count (integer) : repeat every command in history buffer count times
~~~~~~~~~~~~~~~~~~~~~~~~
animate
~~~~~~~~~~~~~~~~~~~~~~~~
Update display between each command

Usage: animate rate

rate (integer) : animation timer to fire every (rate) msec, default 50
When on if multiple commands are issued the frame is re-rendered at set framerate
When off all commands will be processed before the display is updated
~~~~~~~~~~~~~~~~~~~~~~~~
history
~~~~~~~~~~~~~~~~~~~~~~~~
Write command history to output (eg: terminal)Usage: history [filename]

filename (string) : optional file to write data to
~~~~~~~~~~~~~~~~~~~~~~~~
clearhistory
~~~~~~~~~~~~~~~~~~~~~~~~
Clear command history
~~~~~~~~~~~~~~~~~~~~~~~~
pause
~~~~~~~~~~~~~~~~~~~~~~~~
Pause execution (for scripting)

Usage: pause msecs

msecs (integer) : how long to pause for in milliseconds
~~~~~~~~~~~~~~~~~~~~~~~~
list
~~~~~~~~~~~~~~~~~~~~~~~~
List available data

Usage: list objects/colourmaps/elements

objects : enable object list (stays on screen until disabled)
          (dimmed objects are hidden or not in selected viewport)
colourmaps : show colourmap list (onlt temporarily shown)
elements : show geometry elements by id in terminal
data : show available data sets in selected object
~~~~~~~~~~~~~~~~~~~~~~~~
timestep
~~~~~~~~~~~~~~~~~~~~~~~~
Set timestep to view

Usage: timestep up/down/value

value (integer) : the timestep to view
up : switch to previous timestep if available
down : switch to next timestep if available
~~~~~~~~~~~~~~~~~~~~~~~~
jump
~~~~~~~~~~~~~~~~~~~~~~~~
Jump from current timestep forward/backwards

Usage: jump value

value (integer) : how many timesteps to jump (negative for backwards)
~~~~~~~~~~~~~~~~~~~~~~~~
model
~~~~~~~~~~~~~~~~~~~~~~~~
Set model to view (when multiple models loaded)

Usage: model up/down/value

value (integer) : the model index to view [1,n]
up : switch to previous model if available
down : switch to next model if available
~~~~~~~~~~~~~~~~~~~~~~~~
reload
~~~~~~~~~~~~~~~~~~~~~~~~
Reload all data of current model/timestep from database
(If no database, will still reload window)
~~~~~~~~~~~~~~~~~~~~~~~~
clear
~~~~~~~~~~~~~~~~~~~~~~~~
Clear all data of current model/timestep

Usage: clear [objects]

objects : optionally clear all object entries
          (if omitted, only the objects geometry data is cleared)

###Input commands:

~~~~~~~~~~~~~~~~~~~~~~~~
file
~~~~~~~~~~~~~~~~~~~~~~~~
Load database or model file
Usage: file "filename"

filename (string) : the path to the file, quotes necessary if path contains spaces
~~~~~~~~~~~~~~~~~~~~~~~~
script
~~~~~~~~~~~~~~~~~~~~~~~~
Run script file
Load a saved script of viewer commands from a file

Usage: script filename

filename (string) : path and name of the script file to load

###Output commands:

~~~~~~~~~~~~~~~~~~~~~~~~
image
~~~~~~~~~~~~~~~~~~~~~~~~
Save an image of the current view
Usage: image [filename]

filename (string) : optional base filename without extension
~~~~~~~~~~~~~~~~~~~~~~~~
images
~~~~~~~~~~~~~~~~~~~~~~~~
Write images in sequence from current timestep to specified timestep

Usage: images endstep

endstep (integer) : last frame timestep
~~~~~~~~~~~~~~~~~~~~~~~~
outwidth
~~~~~~~~~~~~~~~~~~~~~~~~
Set output image width (height calculated to match window aspect)

Usage: outwidth value

value (integer) : width in pixels for output images
~~~~~~~~~~~~~~~~~~~~~~~~
outheight
~~~~~~~~~~~~~~~~~~~~~~~~
Set output image height

Usage: outheight value

value (integer) : height in pixels for output images
~~~~~~~~~~~~~~~~~~~~~~~~
movie
~~~~~~~~~~~~~~~~~~~~~~~~
Encode video of model running from current timestep to specified timestep
(Requires libavcodec)

Usage: movie endstep

endstep (integer) : last frame timestep
~~~~~~~~~~~~~~~~~~~~~~~~
export
~~~~~~~~~~~~~~~~~~~~~~~~
Export object data

Usage: export [format] [object_id/object_name]

format (string) : json/csv/db (left blank: compressed db)
object_id (integer) : the index of the object to export (see: "list objects")
object_name (string) : the name of the object to export (see: "list objects")
If object ommitted all will be exported
~~~~~~~~~~~~~~~~~~~~~~~~
state
~~~~~~~~~~~~~~~~~~~~~~~~
Export all settings as json state file that can be reloaded later

Usage: state ["filename"]

file (string) : name of file to import (default: state.json)

###View/Camera commands:

~~~~~~~~~~~~~~~~~~~~~~~~
rotate
~~~~~~~~~~~~~~~~~~~~~~~~
Rotate model

Usage: rotate axis degrees

axis (x/y/z) : axis of rotation
degrees (number) : degrees of rotation

Usage: rotate x y z

x (number) : x axis degrees of rotation
y (number) : y axis degrees of rotation
z (number) : z axis degrees of rotation
~~~~~~~~~~~~~~~~~~~~~~~~
rotatex
~~~~~~~~~~~~~~~~~~~~~~~~
Rotate model about x-axis

Usage: rotatex degrees

degrees (number) : degrees of rotation
~~~~~~~~~~~~~~~~~~~~~~~~
rotatey
~~~~~~~~~~~~~~~~~~~~~~~~
Rotate model about y-axis

Usage: rotatey degrees

degrees (number) : degrees of rotation
~~~~~~~~~~~~~~~~~~~~~~~~
rotatez
~~~~~~~~~~~~~~~~~~~~~~~~
Rotate model about z-axis

Usage: rotatez degrees

degrees (number) : degrees of rotation
~~~~~~~~~~~~~~~~~~~~~~~~
rotation
~~~~~~~~~~~~~~~~~~~~~~~~
Set model rotation in 3d coords about given axis vector (replaces any previous rotation)

Usage: rotation x y z degrees

x (number) : axis of rotation x component
y (number) : axis of rotation y component
z (number) : axis of rotation z component
degrees (number) : degrees of rotation
~~~~~~~~~~~~~~~~~~~~~~~~
zoom
~~~~~~~~~~~~~~~~~~~~~~~~
Translate model in Z direction (zoom)

Usage: zoom units

units (number) : distance to zoom, units are based on model size
                 1 unit is approx the model bounding box size
                 negative to zoom out, positive in
~~~~~~~~~~~~~~~~~~~~~~~~
translate
~~~~~~~~~~~~~~~~~~~~~~~~
Translate model in 3 dimensions

Usage: translate dir shift

dir (x/y/z) : direction to translate
shift (number) : amount of translation

Usage: translation x y z

x (number) : x axis shift
y (number) : y axis shift
z (number) : z axis shift
~~~~~~~~~~~~~~~~~~~~~~~~
translatex
~~~~~~~~~~~~~~~~~~~~~~~~
Translate model in X direction

Usage: translationx shift

shift (number) : x axis shift
~~~~~~~~~~~~~~~~~~~~~~~~
translatey
~~~~~~~~~~~~~~~~~~~~~~~~
Translate model in Y direction

Usage: translationy shift

shift (number) : y axis shift
~~~~~~~~~~~~~~~~~~~~~~~~
translatez
~~~~~~~~~~~~~~~~~~~~~~~~
Translate model in Z direction

Usage: translationz shift

shift (number) : z axis shift
~~~~~~~~~~~~~~~~~~~~~~~~
focus
~~~~~~~~~~~~~~~~~~~~~~~~
Set model focal point in 3d coords

Usage: focus x y z

x (number) : x coord
y (number) : y coord
z (number) : z coord
~~~~~~~~~~~~~~~~~~~~~~~~
aperture
~~~~~~~~~~~~~~~~~~~~~~~~
Set camera aperture (field-of-view)

Usage: aperture degrees

degrees (number) : degrees of viewing range
~~~~~~~~~~~~~~~~~~~~~~~~
focallength
~~~~~~~~~~~~~~~~~~~~~~~~
Set camera focal length (for stereo viewing)

Usage: focallength len

len (number) : distance from camera to focal point
~~~~~~~~~~~~~~~~~~~~~~~~
eyeseparation
~~~~~~~~~~~~~~~~~~~~~~~~
Set camera stereo eye separation

Usage: eyeseparation len

len (number) : distance between left and right eye camera viewpoints
~~~~~~~~~~~~~~~~~~~~~~~~
nearclip
~~~~~~~~~~~~~~~~~~~~~~~~
Set near clip plane, before which geometry is not displayed

Usage: nearclip dist

dist (number) : distance from camera to near clip plane
~~~~~~~~~~~~~~~~~~~~~~~~
farclip
~~~~~~~~~~~~~~~~~~~~~~~~
Set far clip plane, beyond which geometry is not displayed

Usage: farrclip dist

dist (number) : distance from camera to far clip plane
~~~~~~~~~~~~~~~~~~~~~~~~
zoomclip
~~~~~~~~~~~~~~~~~~~~~~~~
Adjust near clip plane relative to current value

Usage: zoomclip multiplier

multiplier (number) : multiply current near clip plane by this value
~~~~~~~~~~~~~~~~~~~~~~~~
zerocam
~~~~~~~~~~~~~~~~~~~~~~~~
Set the camera postiion to the origin (for scripting, not generally advisable)
~~~~~~~~~~~~~~~~~~~~~~~~
reset
~~~~~~~~~~~~~~~~~~~~~~~~
Reset the camera to the default model view
~~~~~~~~~~~~~~~~~~~~~~~~
camera
~~~~~~~~~~~~~~~~~~~~~~~~
Output camera state for use in model scripts
~~~~~~~~~~~~~~~~~~~~~~~~
resize
~~~~~~~~~~~~~~~~~~~~~~~~
Resize view window

Usage: resize width height

width (integer) : width in pixels
height (integer) : height in pixels
~~~~~~~~~~~~~~~~~~~~~~~~
fullscreen
~~~~~~~~~~~~~~~~~~~~~~~~
Switch viewer to full-screen mode and back to windowed mode
~~~~~~~~~~~~~~~~~~~~~~~~
fit
~~~~~~~~~~~~~~~~~~~~~~~~
Adjust camera view to fit the model in window
~~~~~~~~~~~~~~~~~~~~~~~~
autozoom
~~~~~~~~~~~~~~~~~~~~~~~~
Automatically adjust camera view to always fit the model in window (enable/disable)
~~~~~~~~~~~~~~~~~~~~~~~~
stereo
~~~~~~~~~~~~~~~~~~~~~~~~
Enable/disable stereo projection
If no stereo hardware found will use red/cyan anaglyph mode
~~~~~~~~~~~~~~~~~~~~~~~~
coordsystem
~~~~~~~~~~~~~~~~~~~~~~~~
Switch between Right-handed and Lef-handed coordinate system
~~~~~~~~~~~~~~~~~~~~~~~~
sort
~~~~~~~~~~~~~~~~~~~~~~~~
Sort geometry on demand (with idle timer)

Usage: sort on/off/timer

on : (default) sort after model rotation
off : no sorting
timer : sort after 1.5 second timeout
~~~~~~~~~~~~~~~~~~~~~~~~
rotation
~~~~~~~~~~~~~~~~~~~~~~~~
Set model rotation in 3d coords about given axis vector (replaces any previous rotation)

Usage: rotation x y z degrees

x (number) : axis of rotation x component
y (number) : axis of rotation y component
z (number) : axis of rotation z component
degrees (number) : degrees of rotation
~~~~~~~~~~~~~~~~~~~~~~~~
translation
~~~~~~~~~~~~~~~~~~~~~~~~
Set model translation in 3d coords (replaces any previous translation)

Usage: translation x y z

x (number) : x axis shift
y (number) : y axis shift
z (number) : z axis shift

###Object commands:

~~~~~~~~~~~~~~~~~~~~~~~~
hide
~~~~~~~~~~~~~~~~~~~~~~~~
Hide/show objects/geometry types

Usage: hide/show object_id/object_name

object_id (integer) : the index of the object to hide/show (see: "list objects")
object_name (string) : the name of the object to hide/show (see: "list objects")

Usage: hide/show geometry_type id

geometry_type : points/labels/vectors/tracers/triangles/quads/shapes/lines
id (integer, optional) : id of geometry to hide/show
eg: 'hide points' will hide all objects containing point data
note: 'hide all' will hide all objects
~~~~~~~~~~~~~~~~~~~~~~~~
show
~~~~~~~~~~~~~~~~~~~~~~~~
Hide/show objects/geometry types

Usage: hide/show object_id/object_name

object_id (integer) : the index of the object to hide/show (see: "list objects")
object_name (string) : the name of the object to hide/show (see: "list objects")

Usage: hide/show geometry_type id

geometry_type : points/labels/vectors/tracers/triangles/quads/shapes/lines
id (integer, optional) : id of geometry to hide/show
eg: 'hide points' will hide all objects containing point data
note: 'hide all' will hide all objects
~~~~~~~~~~~~~~~~~~~~~~~~
delete
~~~~~~~~~~~~~~~~~~~~~~~~
Delete objects from database
WARNING: This is irreversable! Backup your database before using!

Usage: delete object_id/object_name

object_id (integer) : the index of the object to delete (see: "list objects")
object_name (string) : the name of the object to delete (see: "list objects")
~~~~~~~~~~~~~~~~~~~~~~~~
load
~~~~~~~~~~~~~~~~~~~~~~~~
Load objects from database
Used when running with deferred loading (-N command line switch)

Usage: load object_id/object_name

object_id (integer) : the index of the object to load (see: "list objects")
object_name (string) : the name of the object to load (see: "list objects")
~~~~~~~~~~~~~~~~~~~~~~~~
select
~~~~~~~~~~~~~~~~~~~~~~~~
Select object as the active object
Used for setting properties of objects
following commands that take an object id will no longer require one)

Usage: select object_id/object_name

object_id (integer) : the index of the object to select (see: "list objects")
object_name (string) : the name of the object to select (see: "list objects")
Leave object parameter empty to clear selection.
~~~~~~~~~~~~~~~~~~~~~~~~
add
~~~~~~~~~~~~~~~~~~~~~~~~
Add a new object and select as the active object

Usage: add [object_nam] [data_type]

object_name (string) : optional name of the object to add
data_type (string) : optional name of the default data type
(points/labels/vectors/tracers/triangles/quads/shapes/lines)
~~~~~~~~~~~~~~~~~~~~~~~~
read
~~~~~~~~~~~~~~~~~~~~~~~~
Read data into selected object, appends to specified data array

Usage: data type

type (string) : data type to load vertices/vectors/normals/values/colours
Before using this command, store the data a json array in a property of same name

~~~~~~~~~~~~~~~~~~~~~~~~
name
~~~~~~~~~~~~~~~~~~~~~~~~
Set object name

Usage: name object_id/object_name newname

object_id (integer) : the index of the object to delete (see: "list objects")
object_name (string) : the name of the object to delete (see: "list objects")
newname (string) : new name to apply
~~~~~~~~~~~~~~~~~~~~~~~~
vertex
~~~~~~~~~~~~~~~~~~~~~~~~
Add a vertex to selected object, appends to vertex array

Usage: vertex x y z

x (number) : vertex X coord
y (number) : vertex Y coord
z (number) : vertex Z coord

(minX/Y/Z or maxX/Y/Z can be used in place of number for model bounding box edges)
~~~~~~~~~~~~~~~~~~~~~~~~
normal
~~~~~~~~~~~~~~~~~~~~~~~~
Add a normal to selected object, appends to normal array

Usage: normal x y z

x (number) : normal X coord
y (number) : normal Y coord
z (number) : normal Z coord

(minX/Y/Z or maxX/Y/Z can be used in place of number for model bounding box edges)
~~~~~~~~~~~~~~~~~~~~~~~~
vector
~~~~~~~~~~~~~~~~~~~~~~~~
Add a vector to selected object, appends to vector array

Usage: vector x y z

x (number) : vector X coord
y (number) : vector Y coord
z (number) : vector Z coord

(minX/Y/Z or maxX/Y/Z can be used in place of number for model bounding box edges)
~~~~~~~~~~~~~~~~~~~~~~~~
value
~~~~~~~~~~~~~~~~~~~~~~~~
Add a float value to selected object, appends to value array

Usage: value val

val (number) : value to append
~~~~~~~~~~~~~~~~~~~~~~~~
colour
~~~~~~~~~~~~~~~~~~~~~~~~
Add a colour value to selected object, appends to colour value array

Usage: colour colourval

colourval (string) : json [r,g,b(,a)] or hex RRGGBB(AA)

###Display commands:

~~~~~~~~~~~~~~~~~~~~~~~~
background
~~~~~~~~~~~~~~~~~~~~~~~~
Set window background colour

Usage: background value/white/black/grey/invert

value (number [0,1]) : sets to greyscale value with luminosity in range [0,1] where 1.0 is white
white/black/grey : sets background to specified value
invert (or omitted value) : inverts current background colour
~~~~~~~~~~~~~~~~~~~~~~~~
alpha
~~~~~~~~~~~~~~~~~~~~~~~~
Set global transparency value

Usage: alpha value

value (integer > 1) : sets alpha as integer in range [1,255] where 255 is fully opaque
value (number [0,1]) : sets alpha as real number in range [0,1] where 1.0 is fully opaque
~~~~~~~~~~~~~~~~~~~~~~~~
axis
~~~~~~~~~~~~~~~~~~~~~~~~
Display/hide the axis legend

Usage: axis (on/off)

on/off (optional) : show/hide the axis, if omitted switches state
~~~~~~~~~~~~~~~~~~~~~~~~
scaling
~~~~~~~~~~~~~~~~~~~~~~~~
Disable/enable scaling, default is on, disable to view model un-scaled
~~~~~~~~~~~~~~~~~~~~~~~~
rulers
~~~~~~~~~~~~~~~~~~~~~~~~
Enable/disable axis rulers (unfinished)
~~~~~~~~~~~~~~~~~~~~~~~~
log
~~~~~~~~~~~~~~~~~~~~~~~~
Over-ride colourmap settings to use log scales
Cycles between ON/OFF/DEFAULT
(default uses original settings for each colourmap)
~~~~~~~~~~~~~~~~~~~~~~~~
antialias
~~~~~~~~~~~~~~~~~~~~~~~~
Enable/disable multi-sample anti-aliasing (if supported by OpenGL drivers)
~~~~~~~~~~~~~~~~~~~~~~~~
localise
~~~~~~~~~~~~~~~~~~~~~~~~
Experimental: adjust colourmaps on each object to fit actual value range
~~~~~~~~~~~~~~~~~~~~~~~~
lockscale
~~~~~~~~~~~~~~~~~~~~~~~~
Enable/disable colourmap lock
When locked, dynamic range colourmaps will keep current values
when switching between timesteps instead of being re-calibrated
~~~~~~~~~~~~~~~~~~~~~~~~
lighting
~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~
colourmap
~~~~~~~~~~~~~~~~~~~~~~~~
Set colourmap on object

Usage: colourmap object_id/object_name [colourmap_id/colourmap_name/"add" | "data"]

object_id (integer) : the index of the object to set (see: "list objects")
object_name (string) : the name of the object to set (see: "list objects")
colourmap_id (integer) : the index of the colourmap to apply (see: "list colourmaps")
colourmap_name (string) : the name of the colourmap to apply (see: "list colourmaps")
add : add a new colourmap to selected object
data (string) : data to load into selected object's colourmap
~~~~~~~~~~~~~~~~~~~~~~~~
pointtype
~~~~~~~~~~~~~~~~~~~~~~~~
Set point-rendering type on object

Usage: pointtype all/object_id/object_name type/up/down

all : use 'all' to set the global default point type
object_id (integer) : the index of the object to set (see: "list objects")
object_name (string) : the name of the object to set (see: "list objects")
type (integer) : Point type [0,3] to apply (gaussian/flat/sphere/highlight sphere)
up/down : use 'up' or 'down' to switch to the previous/next type in list
~~~~~~~~~~~~~~~~~~~~~~~~
pointsample
~~~~~~~~~~~~~~~~~~~~~~~~
Set point sub-sampling value

Usage: pointsample value/up/down

value (integer) : 1=no sub-sampling=50%% sampled etc..
up/down : use 'up' or 'down' to sample more (up) or less (down) points
~~~~~~~~~~~~~~~~~~~~~~~~
border
~~~~~~~~~~~~~~~~~~~~~~~~
Set model border frame

Usage: border on/off/filled

on : line border around model bounding-box
off : no border
filled : filled background bounding box
(no value) : switch between possible values
~~~~~~~~~~~~~~~~~~~~~~~~
title
~~~~~~~~~~~~~~~~~~~~~~~~
Set title heading to following text, use double quotes for titles with spaces
~~~~~~~~~~~~~~~~~~~~~~~~
scale
~~~~~~~~~~~~~~~~~~~~~~~~
Scale applicable objects up/down in size (points/vectors/shapes)

Usage: scale axis value

axis : x/y/z
value (number) : scaling value applied to all geometry on specified axis

Usage: scale geometry_type value/up/down

geometry_type : points/vectors/tracers/shapes
value (number) or 'up/down' : scaling value or use 'up' or 'down' to reduce/increase scaling

Usage: scale object_id/object_name value/up/down

object_id (integer) : the index of the object to set (see: "list objects")
object_name (string) : the name of the object to set (see: "list objects")
value (number) or 'up/down' : scaling value or use 'up' or 'down' to reduce/increase scaling

###Scripting commands:

~~~~~~~~~~~~~~~~~~~~~~~~
next
~~~~~~~~~~~~~~~~~~~~~~~~
Go to next timestep in sequence
~~~~~~~~~~~~~~~~~~~~~~~~
play
~~~~~~~~~~~~~~~~~~~~~~~~
Display model timesteps in sequence from current timestep to specified timestep

Usage: play endstep

endstep (integer) : last frame timestep
If endstep omitted, will loop continually until 'stop' command entered
~~~~~~~~~~~~~~~~~~~~~~~~
stop
~~~~~~~~~~~~~~~~~~~~~~~~
Stop the looping 'play' command
~~~~~~~~~~~~~~~~~~~~~~~~
open
~~~~~~~~~~~~~~~~~~~~~~~~
Open the viewer window if not already done, for use in scripts
~~~~~~~~~~~~~~~~~~~~~~~~
interactive
~~~~~~~~~~~~~~~~~~~~~~~~
Switch to interactive mode, for use in scripts

###Miscellanious commands:

~~~~~~~~~~~~~~~~~~~~~~~~
shaders
~~~~~~~~~~~~~~~~~~~~~~~~
Reload shader program files from disk
~~~~~~~~~~~~~~~~~~~~~~~~
blend
~~~~~~~~~~~~~~~~~~~~~~~~
Select blending type

Usage: blend mode

mode (string) : normal: multiplicative, add: additive, png: premultiplied for png output
~~~~~~~~~~~~~~~~~~~~~~~~
props
~~~~~~~~~~~~~~~~~~~~~~~~
Print properties on active object or global and view if none selected
~~~~~~~~~~~~~~~~~~~~~~~~
defaults
~~~~~~~~~~~~~~~~~~~~~~~~
Print all available properties and their default values
~~~~~~~~~~~~~~~~~~~~~~~~
test
~~~~~~~~~~~~~~~~~~~~~~~~
Create and display some test data, points, lines, quads
~~~~~~~~~~~~~~~~~~~~~~~~
voltest
~~~~~~~~~~~~~~~~~~~~~~~~
Create and display a test volume dataset
~~~~~~~~~~~~~~~~~~~~~~~~
newstep
~~~~~~~~~~~~~~~~~~~~~~~~
Add a new timestep after the current one
~~~~~~~~~~~~~~~~~~~~~~~~
filter
~~~~~~~~~~~~~~~~~~~~~~~~
Set a data filter on selected object

Usage: filter index min max [range]

index (integer) : the index of the data set to filter on (see: "list objects")
min (number) : the minimum value of the range to filter in or out
max (number) : the maximum value of the range to filter in or out
range (literal) : add range keyword for min/max [0,1] on available data range
                  eg: 0.1-0.9 will filter the lowest and highest 10% of values
~~~~~~~~~~~~~~~~~~~~~~~~
filterout
~~~~~~~~~~~~~~~~~~~~~~~~
Toggle filters on selected object to filter set data range out or in
~~~~~~~~~~~~~~~~~~~~~~~~
clearfilters
~~~~~~~~~~~~~~~~~~~~~~~~
Clear filters on selected object
~~~~~~~~~~~~~~~~~~~~~~~~
cache
~~~~~~~~~~~~~~~~~~~~~~~~
Set the timestep cache size
When cache enabled, timestep data will be loaded into memory for faster access
(currently any size > 0 attempts to cache all steps)

Usage: cache size

size (integer) : number of timesteps, 0 to disable
~~~~~~~~~~~~~~~~~~~~~~~~
noload
~~~~~~~~~~~~~~~~~~~~~~~~
Disable initial loading of object data from database
When set only object names will be loaded, use the "load" command to
subsequently load selected object data

~~~~~~~~~~~~~~~~~~~~~~~~
verbose
~~~~~~~~~~~~~~~~~~~~~~~~
Switch verbose output mode on/off

Usage: verbose [off]
~~~~~~~~~~~~~~~~~~~~~~~~
pngalpha
~~~~~~~~~~~~~~~~~~~~~~~~
Toggle transparent png output
~~~~~~~~~~~~~~~~~~~~~~~~
swapyz
~~~~~~~~~~~~~~~~~~~~~~~~
Set imported model y/z axis swap
~~~~~~~~~~~~~~~~~~~~~~~~
trisplit
~~~~~~~~~~~~~~~~~~~~~~~~
Set imported model triangle subdivision level
~~~~~~~~~~~~~~~~~~~~~~~~
globalcam
~~~~~~~~~~~~~~~~~~~~~~~~
Toggle global camera for all models (default is separate cam for each)
~~~~~~~~~~~~~~~~~~~~~~~~
localshaders
~~~~~~~~~~~~~~~~~~~~~~~~
Toggle loading shaders from working directory
~~~~~~~~~~~~~~~~~~~~~~~~
pointspheres
~~~~~~~~~~~~~~~~~~~~~~~~
Toggle rendering points as triangulated spheres
~~~~~~~~~~~~~~~~~~~~~~~~
toggle
~~~~~~~~~~~~~~~~~~~~~~~~
Toggle a boolean property

Usage: toogle (property-name)

property-name : name of global property to switch
~~~~~~~~~~~~~~~~~~~~~~~~
volchannels
~~~~~~~~~~~~~~~~~~~~~~~~
Set volume rendering channels 1 (luminance) 3/4 (rgba)
~~~~~~~~~~~~~~~~~~~~~~~~
volres
~~~~~~~~~~~~~~~~~~~~~~~~
Set volume rendering data voxel resolution X Y Z
~~~~~~~~~~~~~~~~~~~~~~~~
volmin
~~~~~~~~~~~~~~~~~~~~~~~~
Set volume rendering min bound X Y Z
~~~~~~~~~~~~~~~~~~~~~~~~
volmax
~~~~~~~~~~~~~~~~~~~~~~~~
Set volume rendering max bound X Y Z
~~~~~~~~~~~~~~~~~~~~~~~~
inscale
~~~~~~~~~~~~~~~~~~~~~~~~
Set scaling of input data X Y Z
~~~~~~~~~~~~~~~~~~~~~~~~
volsubsample
~~~~~~~~~~~~~~~~~~~~~~~~
Set volume subsampling X Y Z
~~~~~~~~~~~~~~~~~~~~~~~~
createvolume
~~~~~~~~~~~~~~~~~~~~~~~~
Create a static volume object which will receive all following volumes as timesteps
