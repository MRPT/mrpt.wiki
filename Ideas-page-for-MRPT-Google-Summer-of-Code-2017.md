**Table of contents**
 * [1. Important information for Students](#important-information-for-students)
 * [2. Students interested in applying](#students-interested-in-applying)
 * [3. Ideas list for GSoC2017](#ideas-list-for-gsoc-2017)

### Important information for Students
* [GSoC2017 website](http://g.co/gsoc). It is **fundamental** to read all rules and documents from Google before writing a proposal.
* GSoC [mailing list](https://groups.google.com/forum/#!forum/google-summer-of-code-discuss): You can ask general questions here.
* [GSoC 2017 timeline](https://developers.google.com/open-source/gsoc/timeline)
* **March 20 16:00 UTC-April 3 16:00 UTC**: **Students can apply in this period only!**


Being accepted as a GSoC student is a quite competitive process. Please, if you wish to submit a proposal, consider becoming familiar with the involved technologies first. Simply copying and pasting from this page will not be accepted.

### How you will be evaluated if you are an accepted student
Student projects **will be paid only if**: 
  * Midterm (XXX 2017): A pull request is requested that...
    * Builds, ideally in travis-ci
    * Has, at least, stubbed out new functionality
    * Code has appropriate Doxygen documentation
    * Has a stubbed out example/tutorial/ROS launch file that builds/runs without errors
    * It observes the recommendations in "[How to contribute](https://github.com/MRPT/mrpt/wiki/HowToContribute)", which include [C++ style suggestions](https://github.com/MRPT/mrpt/blob/master/doc/MRPT_Coding_Style.md).
  * End of summer (XXX 2017): 
    * A complete pull request that builds, full Doxygen documentation, unit test if applicable, complete functionality.
    * A video (e.g. on YouTube) demonstrating your code.

### Students interested in applying

  - You **must already** be proficient in C++.
  - Take your time to learn about [MRPT](http://www.mrpt.org/). Try watching some [YouTube videos](https://www.youtube.com/results?search_query=mrpt), reading [tutorials](http://www.mrpt.org/Tutorials), downloading it and launching demo applications, for example. Getting familiar with [ROS](http://www.ros.org/) and MRPT ROS packages would be a plus.
  - Take a look at the projects in the ["GSoC ideas page"](https://github.com/MRPT/mrpt/wiki/Ideas-page-for-MRPT-Google-Summer-of-Code-2017). Discuss those of your interest, or your own ideas, in the [MRPT forum/mailing list](https://groups.google.com/forum/#!forum/mrpt-users).
  - Read carefully about Google's student eligibility rules.
  - Sign up in [GSoC](https://summerofcode.withgoogle.com/) and post your **project proposal** to the MRPT Organization. Your proposal **should include**: 
    - A coding portfolio of past/current projects.
    - Your GitHub/GitLab/... username.
    - A detailed description of your project proposal, including initial plans for research directions and a list of key and optional features to be coded as time permits.
    - Will you be working full-time on the project during the summer? Will you have other commitments too (a second job, classes, etc)?
    - Why do you feel motivated to undertake this particular project? :-)

Rules say that all communications between students and mentors **should** happen in public: please, use the MRPT mailing list or GitHub comments in pull-requests or commits whenever possible, before and during GSoC.

***

### Ideas list for GSoC 2017

[MRPT](http://www.mrpt.org/) provides developers with portable and well-tested applications and C++ libraries covering data structures and algorithms employed in common robotics research areas. [ROS](http://ros.org/) (Robot Operating System), supported by the [OSRF](http://www.osrfoundation.org/), provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

List of potential mentors (pairing of projects to mentors will be done when Google decides the number of slots assigned to MRPT):
  - Jose Luis Blanco ([@jlblancoc](https://github.com/jlblancoc))
  - Hunter Laux ([@jolting](https://github.com/jolting))
  - Javier G. Monroy ([@JGMonroy](https://github.com/JGMonroy))
  - Jesus Briales ([@jesusbriales](https://github.com/jesusbriales))
  - Emilio Sanjurjo ([@EmilioSanjurjo](https://github.com/EmilioSanjurjo))
  - Eduardo Fernandez-Moral ([@EduFdez](https://github.com/EduFdez))
  - Francisco Ángel Moreno-Dueñas ([@famoreno](https://github.com/famoreno))

***

#### Project #1: Web-based UI

* **Brief description:** Robots are quickly becoming part of the Internet of Things. Naturally, a web-based UI is ideal for an Internet connected robot. You will be providing a web-based UI for MRPT. The backend RESTful web service must be able to interact with a native MRPT application and the frontend must be able to run in a Chrome browser. You will use a MVC design pattern, so that new web applications can be easily developed and maintained. A native C++ WebSocket library such as libwebsockets should be used to efficiently stream real-time data from the MRPT app to the browser.

* **Expected results**:
At least two applications. The applications may be web-based clones similar to a current wxwidget applications. At least one application must be able to render robot poses, observations and maps in 3D using real-time data.

* **Knowledge prerequisites:** C++, WebSockets, REST, MVC, JavaScript(e.g. AngularJS, socket.io), WebGL
* **Difficulty level:** Middle

***

#### Project #2: Algorithm improvements to KD-Tree module: applications to ICP

![mrpt_icp_demo](http://img.youtube.com/vi/GA06nU3drhc/mqdefault.jpg)

* **Brief description:** [`nanoflann`](https://github.com/jlblancoc/nanoflann/) is a children project from MRPT, born as a smaller and faster version of the widely-used (OpenCV, PCL) FLANN C++ library for kd-tree neighbor search. `nanoflann` is especially efficient for **finding nearest neighbors** in 2D/3D point clouds, an operation at the heart of most [ICP algorithms](https://en.wikipedia.org/wiki/Iterative_closest_point) for robot SLAM and localization. 
A key feature missing from `nanoflann` is the ability to support dynamic point clouds: at present, adding just 1 point to a pointcloud of 1e6 points would force rebuilding the kd-tree index, a costly operation. The goal of this project would be, among other minor improvements, the introduction of two **dynamic strategies**: (a) rebuild threshold, and (b) the [logarithm method](http://www.cse.cuhk.edu.hk/~taoyf/course/wst501/notes/lec11.pdf). In theory, (b) is better, but both should be implemented and benchmarked, among them, and other kd-tree C++ libraries, so we could be an informed decision about which is the most efficient implementation we should use in MRPT and other robotics software.
In the way, `nanoflann` could be renamed something else, like `libkdt` or anything even more creative!
* **Expected results**: An improved version of `nanoflann`, capable of handling dynamic datasets efficiently. MRPT ICP, perhaps after modifications, should build against the new kd-tree code. The results of the above mentioned benchmark, along with run-time improvements of ICP runs over public datasets of 3D point clouds.
* **Knowledge prerequisites:** C++, algorithms complexity analysis.
* **Difficulty level:** Middle.

***

#### Project #3: Continue the development of mvsim

[![MvSim intro](https://img.youtube.com/vi/xMUMjEG8xlk/0.jpg)](https://www.youtube.com/watch?v=xMUMjEG8xlk)

* **Brief description:** [mvsim](https://github.com/ual-arm-ros-pkg/mvsim) is a children project of MRPT that allows real-time dynamic simulation of multiple vehicles. 
MultiVehicle simulator (mvsim) is a lightweight, realistic dynamical simulator for 2D ("2.5D") vehicles and robots. 
It is tailored to analysis of vehicle dynamics, wheel-ground contact forces and accurate simulation of typical robot sensors (e.g. laser scanners). It includes a C++ library `mvsim`, a standalone app and a ROS node. 

* **Expected results**: 
  * Improve the existing prototype vehicle models to have more realistic kinematics and dynamics. A central point is fully understanding the forces involved in the vehicle propulsion, tire-ground interaction, etc.
  * Maintenance of documentation explaining the Mechanical/Physics models, the existing (and newly created) APIs, etc.
  * Integration with MATLAB (via MEX and Matlab classes).
  * Simple C++ and/or MATLAB examples demonstrating different interesting behavior: vehicle slippage, slipping angle while maneuvering, a vehicle pushing a heavy block, etc. (Many of these are already there, but should be sorted, documented, etc.)
  * (Optional) Create new vehicle models, e.g. a tractor.

* **Knowledge prerequisites:** C++, Dynamics/Mechanics.
* **Difficulty level:** Middle.


***

#### Project #4: New GUI app to visualize and edit robot-made maps

* **Brief description:** 
  * During 2005-2008 there existed a complex GUI application with this purpose called `SimpleMapsViewer`, but it was Windows-only (written in Borland C++ Builder!) so it was dropped when MRPT became crossplatform. 
  * It is strongly recommended to have a look at a working snapshot of the old app (from 2008!) to get an idea of the expected basic functionality: [SimpleMapsViewer-MRPT-0.5.3-win32.zip](http://ingmec.ual.es/~jlblanco/downloads/SimpleMapsViewer-MRPT-0.5.3-win32.zip) Use: Extract the ZIP, execute `SimpleMapsViewer.exe` and load the example map file `localization_demo.simplemap`.
  * At present, the only similar app in MRPT is [observations2map](http://www.mrpt.org/list-of-mrpt-apps/application-observations2map/), which allows generating metric map but without a GUI and without edit possibilities.

* **Expected results**: A new GUI app should be able to load recent versions of MRPT simple maps as generated from ICP-SLAM or RBPF-SLAM. The app must allow inspecting the raw observations (at least, 2D LIDAR scans and monocular and stereo images) and generate one or more metric maps according to user-given parameters, e.g. 2D point clouds, 2D occupancy grid maps, a 3D octomap, etc.

* **Knowledge prerequisites:** C++, GUI design (Qt or wxWidgets).

* **Difficulty level:** Middle




#### Project #5: Robust SLAM/localization with artificial visual landmarks and stereo vision

* **Brief description:** Design a set of ["QR code-like"](https://en.wikipedia.org/wiki/QR_code) bidimensional markers suitable for recognition from several meters away, write (or integrate existing? [AprilTags](https://april.eecs.umich.edu/wiki/index.php/AprilTags)?) C++ code to detect and unequivocally identify them by some unique ID numbers in stereo images. A set of non-aligned points (a bidi array of corners?) must be detected with (sub)pixel accuracy to enable the optimization algorithm to converge to a non-degenerate solution.
With all these, you can write code for automatically reconstruct the 3D pose (SE3) of all markers **and** the exact trajectory of the camera. This is called Bundle Adjustment or SLAM, and consists in solving an optimization problem, most of its pieces already implemented in MRPT. Also, once a map of markers is generated, one can run the optimization for the camera poses only, allowing accurate and robust localization, with applications to autonomous vehicle navigation, augmented reality, etc. 

* **Expected results**:
 * A new C++ class in `mrpt-detectors` for QR-like markers detection. When finished, its integration into OpenCV will be considered.
 * Generic new C++ classes in `mrpt-slam` for SLAM and localization with visual markers.
 * A working application capable of running the new methods on live or offline stereo visual datasets. 
 * The method **must** work for professional stereo cameras (e.g. Bumblebee2). The organization will provide the student with stereo images of the markers designed by him/her. 
 * The method **may** optionally also work with a pair of consumer-grade webcams, in the case the student wants to print his/her own markers for testing at home.
* **Knowledge prerequisites:** C++, computer vision, OpenCV, numerical optimization.
* **Difficulty level:** Middle

***

#### *Mini*-project #XX: Extend existing ROS packages for grabbing and playing back MRPT datasets

![mrpt-datasets](http://img.youtube.com/vi/RZhMZWRplO0/mqdefault.jpg)

(A proposal must comprise *two* "mini" projects to be eligible)

* **Brief description:** [Many datasets](http://www.mrpt.org/robotics_datasets) are available in MRPT [Rawlog format](http://www.mrpt.org/Rawlog_Format) or can be imported to it (e.g. [Carmen](http://carmen.sourceforge.net/intro.html) logs). ROS log format (rosbag) is incompatible, so run-time or off-line conversion tools are required if Rawlog datasets want to be used in a ROS application.
  * [mrpt_rawlog](http://wiki.ros.org/mrpt_rawlog) ROS wiki page of existing packages. Very limited set of sensors are implemented at present.
* **Expected results**: Being able to view all/most sensory data from a complex Rawlog dataset, e.g. [Málaga Urban Dataset](http://www.mrpt.org/MalagaUrbanDataset), in ROS RViz. It may be done via run-time on-the-fly conversion (easier) or by a new command-line tool capable of converting among `rawlog` and `rosbag` formats (harder).
* **Knowledge prerequisites:** C++, GNU/Linux.
* **Difficulty level:** Low / Middle-Low.

***

#### Project #6: Port `mrpt::gui` GUI classes from wxWidgets to Qt

![mrpt_screenshot_example_opengl_objects_demo](http://www.mrpt.org/wp-content/uploads/2013/10/screenshot_example_opengl_objects_demo.png)

* **Brief description:** MRPT offers C++ classes under [`mrpt::gui`](http://reference.mrpt.org/devel/group__mrpt__gui__grp.html) for easily prototyping command-line apps capable of 2D and 3D rendering, without having to worry about message loops, multithreading, etc. All this runs behind scenes. At present, MRPT classes built upon wxWidgets GUI components. However, there exist other nice Qt alternatives, especially for 2D plots, so porting the code to Qt would be a great improvement. 
  - See also: https://github.com/MRPT/mrpt/issues/107 
* **Expected results**: `mrpt::gui` should build with wxWidgets **or** Qt, and the user API should be unaffected by the underlying GUI library. All existing examples and apps should compile with the new Qt GUI and run without problems.
* **Knowledge prerequisites:** C++, Qt.
* **Difficulty level:** Easy

***


#### *Mini*-project #7: Proposal to port existing website to a static generator system

(A proposal must comprise *two* "mini" projects to be eligible)

* **Brief description:** Propose a plan to port http://www.mrpt.org/ from WordPress to an appropriate modern static-page generator (e.g. Pelican). This includes writing small plugins (Python?) or templates to handle special pages with a particular, normalized form (e.g. [datasets](http://www.mrpt.org/robotics_datasets)).

* **Expected results**: 
  * Replicate all content in http://www.mrpt.org/ from a static HTML generator.

* **Knowledge prerequisites:** Python, HTML5, CSS.
* **Difficulty level:** Middle-Low.


***


#### New project template:

* **Brief description:** 
* **Expected results**: 
* **Knowledge prerequisites:**
* **Difficulty level:**
