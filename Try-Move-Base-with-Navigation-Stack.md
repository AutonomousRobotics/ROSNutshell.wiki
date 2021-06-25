# Sending Goals to Turtlebot3 Navigation Stack
>Adapted From Sending Goals to the Navigation Stack - Python ROS node version

## Navigation Stack --> navigation-ROSwiki
<p align="center">
<img src="https://user-images.githubusercontent.com/86387081/123408785-5fb8af00-d5e8-11eb-9712-c77ad8606a31.png" width="640" height="360" />
</p>

This tutorial will teach you how to send the simple goal to move_base node with python code.
## ActionLib --> AcionLib-ROSwiki
* goal
* result
* feedback
## Try it yourself
1. Create new package
```
cd ~/your_ws/src
catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
```
2. Make scripts folder in src of the beginner_tutorials package
```
cd ./beginner_tutorials
mkdir scripts
```
3. Put the following code in to ~/your_ws/src/beginner_tutorials/scripts

<details>
<summary>Create new file in VSCode and copy this</summary>
<br>
This is how you dropdown.
</details>