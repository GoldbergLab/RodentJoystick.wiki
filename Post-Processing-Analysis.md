#Data Analysis Scripts
##make_plots
### np_js_distribution		
plots the nosepoke joystick onset distribution		
### np_post_distribution		
plots the nosepoke post touch onset distribution		
### holdtime_firstcontact_distribution		
computes and plots the holdtime distribution under a certain threshold, looking at the longest time within a single contact
##Activity Heat Maps
###activity_summary_heat_maps
performs all of the analysis listed below on a single figure
###activity_heat_map		
heat map of joystick position during valid trajectories		
###velocity_heat_map		
heat map of trajectory velocities using median		
###velocityvar_heat_map
heat map of trajectory velocity variation using difference between 75th and 25th percentiles for each cell.
###accel_heat_map
heat map of trajectory acceleration at each point in (x,y) space using median measure
###accelvar_heat_map
heat map of trajectory acceleration variation at each point in (x,y) space using difference between 75th and 25th percentiles
###acceltan_heat_map
heat map of tangential trajectory acceleration at each point in (x,y) space using median as a measure.
###get_vel_accel_distr
returns all information required for the above distributions/plots (data only)

##Trajectory analysis
###multi_trajectory_analysis
generates trajectory analysis of magnitude of several days on one set of plots
###trajectory_analysis





