# LavaVu docs

TODO: Placeholder only, Update these! Preferrably change output of "help manual" to markdown formatted

## User Interface commands

Hold the Left mouse button and drag to Rotate about the X & Y axes

Hold the Right mouse button and drag to Pan (left/right/up/down)

Hold the Middle mouse button and drag to Rotate about the Z axis

Hold [shift] and use the scroll wheel to move the clip plane in and out.


```
#!

[F1]         Print help
[UP]         Previous command in history if available
[DOWN]       Next command in history if available
[ALT+UP]     Load previous model in list at current time-step if data available
[ALT+DOWN]   Load next model in list at current time-step if data available
[LEFT]       Previous time-step
[RIGHT]      Next time-step
[Page Up]    Select the previous viewport if available
[Page Down]  Select the next viewport if available
[Home]       View All mode ON/OFF, shows all objects in a single viewport
[End]        ViewPort mode ON/OFF, shows all viewports in window together


Hold [ALT] plus:
[`]          Full screen ON/OFF
[*]          Auto zoom to fit ON/OFF
[/]          Stereo ON/OFF
[\]          Switch coordinate system Right-handed/Left-handed
[|]          Switch rulers ON/OFF
[,]          Switch to next particle rendering texture
[+/=]        More particles (reduce sub-sampling)
[-]          Less particles (increase sub-sampling)

[a]          Hide/show axis
[b]          Background colour switch WHITE/BLACK
[B]          Background colour gray
[c]          Camera info: XML output of current camera parameters
[d]          Draw quad surfaces as triangle strips ON/OFF
[f]          Frame box mode ON/FILLED/OFF
[g]          Colour map log scales override DEFAULT/ON/OFF
[i]          Take screen-shot and save as png/jpeg image file
[j]          Experimental: localise colour scales, minimum and maximum calibrated to each object drawn
[J]          Restore original colour scale min & max
[k]          Lock colour scale calibrations to current values ON/OFF
[l]          Lighting ON/OFF
[m]          Model bounding box update - resizes based on min & max vertex coords read
[n]          Recalculate surface normals
[o]          Print list of object names with id numbers.
[r]          Reset camera viewpoint
[q] or [ESC] Quit program
[u]          Backface Culling ON/OFF
[w]          Wireframe ON/OFF

[v]          Increase vector size scaling
[V]          Reduce vector size scaling
[t]          Increase tracer size scaling
[T]          Reduce tracer size scaling
[p]          Increase particle size scaling
[P]          Reduce particle size scaling
[s]          Increase shape size scaling
[S]          Reduce shape size scaling

[p] [ENTER]  hide/show all particle swarms
[v] [ENTER]  hide/show all vector arrow fields
[t] [ENTER]  hide/show all tracer trajectories
[q] [ENTER]  hide/show all quad surfaces (scalar fields, cross sections etc.)
[u] [ENTER]  hide/show all triangle surfaces (isosurfaces)
[s] [ENTER]  hide/show all shapes
[i] [ENTER]  hide/show all lines

Verbose commands:
help commands [ENTER] -- list of all verbose commands
help * [ENTER] where * is a command -- detailed help for a command

```



##Miscellanious commands:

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
If endstep omitted, will loop back to start until 'stop' command entered
~~~~~~~~~~~~~~~~~~~~~~~~
stop
~~~~~~~~~~~~~~~~~~~~~~~~
Stop the looping 'play' command
~~~~~~~~~~~~~~~~~~~~~~~~
script
~~~~~~~~~~~~~~~~~~~~~~~~
Run script file
Load a saved script of viewer commands from a file

Usage: script filename

filename (string) : path and name of the script file to load

View/camera commands:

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
Output camera view as XML for use in model scripts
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

Output commands:

~~~~~~~~~~~~~~~~~~~~~~~~
image
~~~~~~~~~~~~~~~~~~~~~~~~
Save an image of the current view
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
dump
~~~~~~~~~~~~~~~~~~~~~~~~
Dump object vertices & values to CSV

Usage: dump object_id/object_name

object_id (integer) : the index of the object to export (see: "list objects")
object_name (string) : the name of the object to export (see: "list objects")
~~~~~~~~~~~~~~~~~~~~~~~~
json
~~~~~~~~~~~~~~~~~~~~~~~~
Dump object data to JSON file for viewing in WebGL viewer

Usage: json object_id/object_name

object_id (integer) : the index of the object to export (see: "list objects")
object_name (string) : the name of the object to export (see: "list objects")
If object ommitted all will be exported

Object commands:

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
eg: 'hide points' will hide all point data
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
eg: 'hide points' will hide all point data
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
file
~~~~~~~~~~~~~~~~~~~~~~~~
Load database or model file
Usage: file "filename"

filename (string) : the path to the file, quotes optional but necessary if path contains spaces

Display commands:

~~~~~~~~~~~~~~~~~~~~~~~~
background
~~~~~~~~~~~~~~~~~~~~~~~~
Set window background colour

Usage: background value/white/black/grey/invert

value (number [0,1]) : sets to greyscale value with luminosity in range [0,1] where 1.0 is white
~~~~~~~~~~~~~~~~~~~~~~~~
alpha
~~~~~~~~~~~~~~~~~~~~~~~~
Set global transparency value

Usage: alpha value

value (integer > 1) : sets alpha as integer in range [1,255] where 255 is fully opaque
value (number [0,1]) : sets alpha as real number in range [0,1] where 1.0 is fully opaque
~~~~~~~~~~~~~~~~~~~~~~~~
opacity
~~~~~~~~~~~~~~~~~~~~~~~~
Set object transparency value

Usage: opacity object_id/object_name value

object_id (integer) : the index of the object (see: "list objects")
object_name (string) : the name of the object (see: "list objects")
value (integer > 1) : sets alpha as integer in range [1,255] where 255 is fully opaque
value (number [0,1]) : sets alpha as real number in range [0,1] where 1.0 is fully opaque
~~~~~~~~~~~~~~~~~~~~~~~~
axis
~~~~~~~~~~~~~~~~~~~~~~~~
Display/hide the axis legend

Usage: axis (on/off)

on/off (optional) : show/hide the axis, if omitted switches state
~~~~~~~~~~~~~~~~~~~~~~~~
cullface
~~~~~~~~~~~~~~~~~~~~~~~~
Switch surface face culling (global setting)

Will not effect objects with cullface set explicitly
~~~~~~~~~~~~~~~~~~~~~~~~
wireframe
~~~~~~~~~~~~~~~~~~~~~~~~
Switch surface wireframe (global setting)

Will not effect objects with wireframe set explicitly
~~~~~~~~~~~~~~~~~~~~~~~~
trianglestrips
~~~~~~~~~~~~~~~~~~~~~~~~
Draw quad surfaces with triangle strips
(Default is on, provides better detail for terrain surfaces)
~~~~~~~~~~~~~~~~~~~~~~~~
redraw
~~~~~~~~~~~~~~~~~~~~~~~~
Redraw all object data, required after changing some parameters but may be slow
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
Enable/disable lighting for objects that support this setting
~~~~~~~~~~~~~~~~~~~~~~~~
colourmap
~~~~~~~~~~~~~~~~~~~~~~~~
Set colourmap on object

Usage: colourmap object_id/object_name [colourmap_id/colourmap_name | "data"]

object_id (integer) : the index of the object to set (see: "list objects")
object_name (string) : the name of the object to set (see: "list objects")
colourmap_id (integer) : the index of the colourmap to apply (see: "list colourmaps")
colourmap_name (string) : the name of the colourmap to apply (see: "list colourmaps")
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
glyphquality
~~~~~~~~~~~~~~~~~~~~~~~~
Set vector/tracer/shape rendering quality

Usage: glyphquality value

value (integer) : 0=flat, [1-10] increasing quality of 3d glyphs (default 2)
~~~~~~~~~~~~~~~~~~~~~~~~
tracerscale
~~~~~~~~~~~~~~~~~~~~~~~~
Enable/disable scaled tracers (earlier timesteps = narrower lines)
~~~~~~~~~~~~~~~~~~~~~~~~
tracersteps
~~~~~~~~~~~~~~~~~~~~~~~~
Limit tracer time-steps to plot

Usage: tracersteps limit

limit (integer) : maximum steps back in time to plot of tracer trajectory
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
filled : filled background bounding box(no value) : switch between possible values
~~~~~~~~~~~~~~~~~~~~~~~~
title
~~~~~~~~~~~~~~~~~~~~~~~~
Clear title heading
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
~~~~~~~~~~~~~~~~~~~~~~~~
select
~~~~~~~~~~~~~~~~~~~~~~~~
Select object as the active object
Used for setting properties of objects

Usage: select object_id/object_name

object_id (integer) : the index of the object to select (see: "list objects")
object_name (string) : the name of the object to select (see: "list objects")
Leave object parameter empty to clear selection.

