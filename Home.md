Welcome to the RodentJoystick wiki! This wiki contains information about both joystick creation, maintenance, and data analysis.
# Building a Joystick

#Running the System

# Data Analysis
This section describes the general process for using the scripts from the repository. For more information, check the specific file documentation.

## Post Processing Pipeline

Raw .dat files  _--ppscript-->_   combined .mat files   _--xy_makestruct-->_   jstruct _--xy_getstats-->_ stats

### ppscript
ppscript(x) processes all the individual .dat files and combines them into .mat files, placing them into a subdirectory comb in dir x. These combined .mat files represent a single "bout" of data collection. 

### xy_makestruct
After this step is executed, xy_makestruct(x/comb) takes all the combined matlab files and creates a single struct summarizing all the data (called jstruct).

### xy_getstats
stats = xy_getstats(jstruct) processes the jstruct and returns a structure with statistics information. Postprocessing scripts use both the jstruct and stats structures as arguments - but never the raw .dat or even .mat files (at least not currently).

### doAllpp
doAllpp(x) takes a directory and performs both steps (and additional analysis), saving the jstruct, stats, and other important structs in the same directory
After this step is executed, any number of Post Processing routines can be called.

##Analysis Scripts
### np_js_distribution
plots the nosepoke joystick onset distribution
### np_post_distribution
plots the nosepoke post touch onset distribution
### holdtime_firstcontact_distribution
computes and plots the holdtime distribution under a certain threshold, looking at the longest time within a single contact
###activity_heat_map
heat map of joystick position during valid trajectories
###velocity_heat_map
heat map of trajectory velocities using median
###velocity_heat_
