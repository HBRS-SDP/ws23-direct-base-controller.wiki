## Direct Base Controller - Wiki
This is the wiki page of youbot project. Youbot is a robot who receives a target positition. The main node here is named "direct_base_controller", which receives the target position. It calculates the error (difference) between the target position and the base frame. If there is no difference then the youbot stops. Otherwise, the youbot moves as long as it is has not reached to its destination or it has not found any obstacles within its collision distance. Also the youbot contains a speed limiter which makes sure it will never exceeds the maximum speed limit. Below is a flowchart of the system.


![Screenshot 2023-11-27 131459](https://github.com/HBRS-SDP/ws23-direct-base-controller/assets/71880369/b45a3c06-95e6-4844-af8b-c3743b003d18)

This repository is a port from [here](https://github.com/b-it-bots/mas_navigation/tree/melodic/mcr_direct_base_controller).

------------------------------------------------------

### Codes:
#### This project is a c++ translation of a previously developed project in ROS 1 using python, In the following you may find the original codes for the different components.
Class ComponentWisePoseErrorMonitor [Click here](https://github.com/b-it-bots/mas_common_robotics/blob/noetic/mcr_monitoring/mcr_geometric_relation_monitors/ros/src/mcr_geometric_relation_monitors_ros/component_wise_pose_error_monitor.py).

Class ComponentWisePoseErrorCalculator [Click here](https://github.com/b-it-bots/mas_common_robotics/blob/noetic/mcr_manipulation/mcr_manipulation_measurers/ros/src/mcr_manipulation_measurers_ros/component_wise_pose_error_calculator.py).

Class TwistSynchronizer [Click here](https://github.com/b-it-bots/mas_common_robotics/blob/noetic/mcr_controllers/mcr_twist_synchronizer/ros/src/mcr_twist_synchronizer_ros/twist_synchronizer.py).

Class TwistLimiter [Click here](https://github.com/b-it-bots/mas_common_robotics/blob/noetic/mcr_controllers/mcr_twist_limiter/ros/src/mcr_twist_limiter_ros/twist_limiter.py).

Class TwistController [Click here](https://github.com/b-it-bots/mas_common_robotics/blob/noetic/mcr_controllers/mcr_twist_controller/ros/src/mcr_twist_controller_ros/twist_controller.py).

------------------------------------------------------

### Visualization:
1. Under the [link](https://youtu.be/dCNE8KJjhm4) you may find the performance of youbot without any obstacles.


2. Under the [link](https://youtu.be/9GrpPlnJtbE) you may find the performance of youbot with obstacles. 


3. Under the [link](https://youtu.be/RXQewrwJDi8) you may find the performance of youbot with node life cycle feature.

------------------------------------------------------

### Passed User Stories:
We met all five user stories defined for the youbot performance.

1. The codes are written in c++ for ROS 2 (rolling) environment.
2. The youbot moves towards the arbitrary target position.
3. The youbot employs the lifecycle node.
4. The parameters in the project are configurable.
5. The obstacle avoidance is the last user story defind for the youbot.

------------------------------------------------------

### Parameter Configuration:
In each run you change the parameter of the youbot using the config.yaml file.
![param config](https://github.com/HBRS-SDP/ws23-direct-base-controller/assets/113184357/c94dee90-a622-4a26-b051-de4ef791997d)
