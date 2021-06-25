#!/usr/bin/env python
# license removed for brevity

import rospy

# Brings in the SimpleActionClient
import actionlib
# Brings in the .action file and messages used by the move base action
from move_base_msgs.msg import MoveBaseAction, MoveBaseGoal
from geometry_msgs.msg import PoseStamped


class Turtlebot3():
  def __init__(self, test_move = False):
    # For movebase
    # Create an action client called "move_base" with action definition file "MoveBaseAction"
    self.client = actionlib.SimpleActionClient('move_base',MoveBaseAction)

    # Waits until the action server has started up and started listening for goals.
    self.client.wait_for_server()


  def trajectory_execute(self,pose): 
      
    self.group.set_pose_target(pose, end_effector_link="tool_ee_link")
    self.group.go(wait=True)
    self.group.stop()
    self.group.clear_pose_targets()

  def get_movebaseGoal_from(self,target_list):
    goal = MoveBaseGoal()
    goal.target_pose.header.frame_id = "map"
    goal.target_pose.header.stamp = rospy.Time.now()
    goal.target_pose.pose.position.x = target_list[0]
    goal.target_pose.pose.position.y = target_list[1]
    goal.target_pose.pose.position.z = target_list[2]

    goal.target_pose.pose.orientation.w = 1.0
    return goal




  def commander(self):
    print("process start")
    while not rospy.is_shutdown():
        print("Enter target spearated with comma")
        target = input()
        movebaseGoal = self.get_movebaseGoal_from(target)
        self.client.send_goal(movebaseGoal)
        # Waits for the server to finish performing the action.
        wait = self.client.wait_for_result()
        # If the result doesn't arrive, assume the Server is not available
        if not wait:
            rospy.loger("Action server not available!")
            rospy.signal_shutdown("Action server not available!")
        else:
        # Result of executing the action
            print("Goal Reached")
        

if __name__ == '__main__':
    try:
        rospy.init_node('spaghetti_grasping_rgbd_execute', anonymous=True)
        turtle = Turtlebot3()
        turtle.commander()
    except rospy.ROSInterruptException:
        pass
    
    