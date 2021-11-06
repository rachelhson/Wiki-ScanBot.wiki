## After network is connected
1. On Real Robot terminal:
`roslaunch jackal_navigation amcl_demo.launch map_file:=/home/administrator/mymap.yaml`

2. On Laptop terminal: 
`roslaunch jackal_viz view_robot.launch config:=localization`

3. use `pose estimate` tell robot where you are
 
4. carl@carl:~/catkin_ws/src/navigation_module-> nav_test.py

5. put waypoints on `nav_test.py`

6.on Laptop run `rosrun navigation_module nav_test.py`

7. jetson nano : 
- one terminal `rosrun actuator_module movebase_sub`- before moving make it running
  * testing :`rostopic pub /actuator_height std_msgs/Int32 10`
  * testing :`rostopic pub /nav_succeed std_msgs/Bool True`
- another terminal `rosrun actuator_module scanfinish_sub`
  * testing : `rostopic pub /scan_finish std_msgs/Bool True`
8. window machine: 




