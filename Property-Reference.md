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

