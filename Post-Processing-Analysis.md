#Data Analysis Scripts
###Utilities
* **rdir:** returns a list of files or directories (supports arbitrary file matching - ex: rdir([pwd, '\*\*']);
* **draw_heat_map:** draws a heat map, supporting options for logarithmic mapping and color percentiles.
* **hist2d:** computes a 2d histogram from 2 dimensional data.
###make_plots
* **np_js_distribution:** plots the nosepoke joystick onset distribution		
* **np_post_distribution:** plots the nosepoke post touch onset distribution		
* **holdtime_firstcontact_distribution:** computes and plots the hold time distribution under a certain threshold, looking at the longest time within a single contact

###Activity Heat Maps
* **activity_summary_heat_maps:** performs all of the analysis listed below on a single figure
* **activity_heat_map:** heat map of joystick position during valid trajectories		
* **velocity_heat_map:** heat map of trajectory velocities using median	
* **velocityvar_heat_map:** heat map of trajectory velocity variation using difference between 75th and 25th percentiles for each cell.
* **accel_heat_map:** heat map of trajectory acceleration at each point in (x,y) space using median measure
* **accelvar_heat_map:** heat map of trajectory acceleration variation at each point in (x,y) space using difference between 75th and 25th percentiles
* **acceltan_heat_map:**
heat map of tangential trajectory acceleration at each point in (x,y) space using median as a measure.
* **get_vel_accel_distr:** 
loads information required for the above distributions/plots assuming that they have been saved to appropriate directories (data only). also combines data when appropriate rather than compute from scratch.
* **compute_vel_accel_distr:** 
computes all information required for the above distributions/plots (data only) - can be very slow. does it separately for each day.

###Trajectory Analysis
* **trajectory_analysis:** bins trajectories by hold time and then computes percentiles of trajectory distance at each time point
* **multi_trajectory_analysis:** calls trajectory_analysis of magnitude of several days on one set of plots

###Time Distributions
* **hold_time_distr:** plots distribution of hold times using js onset to js offset as measure of hold times
* **rewarded_time_distr:** plots distribution of rewarded hold times
* **rewardrate_distr:** plots distribution of reward rate by time interval
* **joystick_to_reward_distr:** plots distribution of joystick touch onset to reward distribution

#Post Processing GUI
The post processing GUI (pp_gui) is a tool to visualize multiple plots and look at data analysis. It allows selection of multiple different days and allows selection of any combination of plots. The process for making a new function and adding it is described on the page [Guidelines for New Analysis Scripts](https://github.com/GoldbergLab/RodentJoystick/wiki/Guidelines-for-New-Analysis-Scripts)



