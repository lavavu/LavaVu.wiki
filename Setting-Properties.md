##Setting properties

Most of the variables controlling display of objects and views are controlled by properties (see: [[Property Reference]])
None of the properties are case sensitive and will be converted to lower case when processing.

These properties can be changed interactively or in a script by entering the property name followed by = then the desired value

If an object is selected the property is applied to that object

    select myobj
    opacity=0.5

If no object is selected, either the property is applicable to the current view/camera and it is applied there, or otherwise a global property is set.

    border=0    #Applies to view, disabling border
    opacity=0.7 #Applies globally, default opacity

Properties that apply to objects can also be set globally, if the object doesn't have a value set, it will use the global value if found, falling back to a default value if not.

Numerical properties can be incremented or decremented as follows:

    pointsize+=1
    opacity-=0.1

Boolean properties can be set to 1/0 or true/false

Colour properties can be specified by html style strings, [X11 colour names](https://en.wikipedia.org/wiki/X11_color_names#Color_name_chart) or json RGBA arrays

    colour=#ff0000
    colour=red
    colour=rgba(255,0,0,1)
    colour=[1,0,0,1]

From Underworld 2, properties are passed to LavaVu as python dictionaries.
To set a property, pass a dict to the object (for individual object properties) or figure (for global/view properties):

    fig = glucifer.Figure(properties={"margin" : 50})
    arrows = glucifer.objects.VectorArrows(mesh, velocityField, properties={"arrowhead" : 2})

To update the properties of an existing object, replace the properties with a new updated dict. To merge with existing properties use the update method of the dict:

    props = arrows.properties;
    props["arrowhead"] = 3
    arrows.properties = props

    fig.properties = fig.properties.update({"title" : "New Title"})

NB: Directly editing dict properties on objects/figures will not work as it the update to LavaVu is only triggered when the entire properties dict is set to a new value:

    fig.properties["title"] = "New Title"
    fig.show() #Title will not be updated as we don't know it has been changed