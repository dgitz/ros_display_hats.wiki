# Overview


# EVERY (ROS) Device:
 1. Perform the following:\
  `sudo apt-get update`\
  `sudo apt-get upgrade`\
  `sudo apt-get install libopencv-dev`
 1. Navigate to your `catkin_ws/src` folder
 1. `git clone --branch melodic https://github.com/ros-perception/vision_opencv.git`
 1. `cd ..`
 1. `catkin_make`

# ARM7VL
 1. Install `image_transport` package using instructions here: [Instructions](rosinstall_generator ros_comm ros_control joystick_drivers --rosdistro melodic --deps --wet-only --tar > melodic-custom_ros.rosinstall)

