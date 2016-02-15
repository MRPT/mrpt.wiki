## General informacion on GSoC 2016
* [GSoC2016 website](https://summerofcode.withgoogle.com/)
* GSoC mailing list / Google group: https://groups.google.com/forum/#!forum/google-summer-of-code-discuss
* [GSoC 2016 timeline](https://developers.google.com/open-source/gsoc/timeline):
  * ~~8 February, 2016 19:00 UTCMentoring organizations can begin submitting applications to Google.~~
  * 19 February 19:00 UTC Mentoring organization application deadline. **(TODO)**
  * 20 February - 26 February	Google program administrators review organization applications.
  * 29 February 19:00 UTC	List of accepted mentoring organizations published on the Google Summer of Code 2016 site.
  * 29 February - 13 March	Would-be student participants discuss application ideas with mentoring organizations.
  * **14 March 19:00 UTC Student application period opens**.
  * **25 March 19:00 UTC Student application deadline.**
  * 22 April 16:00 UTC	Accepted student proposals announced on the Google Summer of Code 2016 site.
  * Community Bonding Period	Students get to know mentors, read documentation, get up to speed to begin working on their projects.
  * 23 May	Students begin coding for their Google Summer of Code projects; Google begins issuing initial student payments provided tax forms are on file and students are in good standing with their communities.
  * Work Period	Mentors give students a helping hand and guidance on their projects.
  * 20 June 19:00 UTC	Mentors and students can begin submitting mid-term evaluations.
  * 27 June 19:00 UTC	Mid-term evaluations deadline; Google begins issuing mid-term student payments provided passing student survey is on file.
  * Work Period	Mentors give students a helping hand and guidance on their projects.
  * 15 August - 23 August 19:00 UTC	Final week: Students tidy code, write tests, improve documentation and submit their code sample. Students also submit their final mentor evaluation.
  * 23 August - 29 August 19:00 UTC	Mentors submit final student evaluations.
  * 30 August	Final results of Google Summer of Code 2016 announced

## Ideas list for GSoC 2016

### Task #1: Integration of TP-Space reactive navigation into ROS `move_base` 

Use ROS pluginlib to integrate MRPT TP-Space reactive navigation as a local_planner in `move_base`
  * http://wiki.ros.org/move_base
  * http://www.mrpt.org/Obstacle_avoidance
  * There exists at present an independent ROS node for MRPT reactive navigation: [mrpt_reactivenav2d](http://wiki.ros.org/mrpt_reactivenav2d)
 

### Task #2: Write a ROS Range-Bearing (2D/3D) EKF SLAM/Localization node

Useful for features-based mapping and localization: laser corners
This task only includes the definition of a generic SLAM/Localization node, without integration with real sensors. 

### Task #3: Write a ROS Stereo-SLAM/Localization node

Prerequisites: Task #2
Based on artificial landmarks for robust operation.

### Task #4: Write ROS RBPF-SLAM node(s)

MRPT features RBPF-SLAM with different kinds of map models and sensors. Create ROS nodes for some practical cases: 
  * LIDARs + occupancy grid maps. 
  * Range-only sensors + beacon maps. 

