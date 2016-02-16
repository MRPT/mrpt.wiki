### Information for Students
* [GSoC2016 website](https://summerofcode.withgoogle.com/). It is **fundamental** to read all rules and documents from Google before writing a proposal.
* GSoC [mailing list](https://groups.google.com/forum/#!forum/google-summer-of-code-discuss): You can ask general questions here.
* [GSoC 2016 timeline](https://developers.google.com/open-source/gsoc/timeline)

Being accepted as a GSoC student is a quite competitive process. Please, if you wish to submit a proposal, consider becoming familiar with the involved technologies first. Simply copying and pasting from this page will not be accepted.

***

### Ideas list for GSoC 2016

[MRPT](http://www.mrpt.org/) provides developers with portable and well-tested applications and C++ libraries covering data structures and algorithms employed in common robotics research areas. [ROS](http://ros.org/) (Robot Operating System), supported by the [OSRF](http://www.osrfoundation.org/) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

At present (Feb-2016), only a minimal part of MRPT functionality is available to ROS users, hence that many of the project ideas are aimed at **developing MRPT-powered ROS packages**.

***

#### Project #1: Robust SLAM/localization with artificial visual landmarks and stereo vision

* **Brief description:** Design a set of ["QR code-like"](https://en.wikipedia.org/wiki/QR_code) bidimensional markers suitable for recognition from several meters away, write (or integrate existing) C++ code to detect and unequivocally identify them by some unique ID numbers in stereo images. 
With all these, you can write code for automatically reconstruct the 3D pose (SE3) of all markers **and** the exact trajectory of the camera. This is called Bundle Adjustment or SLAM, and consists in solving an optimization problem, most of its pieces already implemented in MRPT. Also, once a map of markers is generated, one can run the optimization for the camera poses only, allowing accurate and robust localization, with applications to autonomous vehicle navigation, augmented reality, etc. 

* **Expected results**:
 * A new C++ class in `mrpt-vision` for QR-like markers detection. When finished, its integration into OpenCV will be considered.
 * Generic new C++ classes in `mrpt-slam` for the SLAM and localization problems. 
 * A working application capable of running the new methods on live or offline stereo visual datasets. 
 * The method **must** work for professional stereo cameras (e.g. Bumblebee2). The organization will provide the student with stereo images of the markers designed by him/her. 
 * The method **may** optionally also work with a pair of consumer-grade webcams, in the case the student wants to print his/her own markers for testing at home.

* **Knowledge prerequisites:** C++, computer vision, OpenCV. Recommended: MRPT, numerical optimization.

* **Difficulty level:** Middle

***

#### Project #2: Integration of MRPT reactive navigators into ROS `move_base`

* **Brief description:** Use ROS pluginlib to integrate MRPT TP-Space reactive navigation as a local_planner in `move_base`. Further reading:
  * http://wiki.ros.org/move_base
  * http://www.mrpt.org/Obstacle_avoidance (Incl
  * There exists at present an independent ROS node for MRPT reactive navigation, [mrpt_reactivenav2d](http://wiki.ros.org/mrpt_reactivenav2d), but it is not integrated into `move_base` 
* **Expected results**: Being able to invoke a 
* **Knowledge prerequisites:** C++, GNU/Linux. Desirable: ROS, MRPT, vehicle kinematics.
* **Difficulty level:** Challenging

***

#### Project #3: ROS package for 2D/3D range-bearing EKF SLAM/Localization

Useful for features-based mapping and localization: laser corners
This task only includes the definition of a generic SLAM/Localization node, without integration with real sensors. 

* **Brief description:** 
* **Expected results**: 
* **Knowledge prerequisites:**
* **Difficulty level:**

***

#### Project #4: ROS package(s) for versatile RBPF-based SLAM

MRPT features RBPF-SLAM with different kinds of map models and sensors. Create ROS nodes for some practical cases: 
  * LIDARs + occupancy grid maps. 
  * Range-only sensors + beacon maps. 

* **Brief description:** 
* **Expected results**: 
* **Knowledge prerequisites:**
* **Difficulty level:**

***

### New project template:

* **Brief description:** 
* **Expected results**: 
* **Knowledge prerequisites:**
* **Difficulty level:**