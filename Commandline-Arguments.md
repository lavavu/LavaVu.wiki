
## Command line arguments

```

Start and end timesteps
 -# : Any integer entered as a switch will be interpreted as the initial timestep to load
      Any following integer switch will be interpreted as the final timestep for output
      eg: -10 -20 will run all output commands on timestep 10 to 20 inclusive
 -c#: caching, set # of timesteps to cache data in memory for
 -P#: subsample points, loading only every #'th
 -A : All objects hidden initially, use 'show object' to display
 -N : No load, deferred loading mode, use 'load object' to load & display from database
 -S : Skip default script, don't run init.script

General options
 -v : Verbose output, debugging info displayed to console
 -o : output mode: all commands entered dumped to standard output,
      useful for redirecting to a script file to recreate a visualisation setup.
 -a : Automation mode, don't activate event processing loop
 -p#: port, web server interface listen on port #
 -q#: quality, web server jpeg quality (0=don't serve images)
 -n#: number of threads to launch for web server #
 -l: use local shaders, locate in working directory not executable directory
 -Q: quiet mode, no status updates to screen

Model options
 -C: global camera, each model shares the same camera view
 -y: swap z/y axes of imported static models
 -T#: subdivide imported static model triangles into #
 -V#,#,#: volume data resolution in X,Y,Z
 -D#,#,#-#,#,#: volume data bounds min/max X,Y,Z
 -e: each data set loaded from non time varying source has new timestep inserted

Image/Video output
 -z#: render images # times larger and downsample for output
 -i/w: write images of all loaded timesteps/windows then exit
 -I/W: write images as above but using input database path as output path for images
 -u: returns images encoded as string data (for library use)
 -U: returns json model data encoded string (for library use)
 -t: write transparent background png images (if supported)
 -m#: write movies of all loaded timesteps/windows #=fps(30) (if supported)
 -xWIDTH,HEIGHT: set output image width (height optional, will be calculated if omitted)

Data export
 -d#: export object id # to CSV vertices + values
 -j#: export object id # to JSON, if # omitted will output all compatible objects
 -g#: export object id # to GLDB (zlib compressed), if # omitted will output all compatible objects
 -G#: export object id # to GLDB (uncompressed), if # omitted will output all compatible objects

Window settings
 -rWIDTH,HEIGHT: resize initial viewer window to width x height
 -h: hidden window, will exit after running any provided input script and output options
```

