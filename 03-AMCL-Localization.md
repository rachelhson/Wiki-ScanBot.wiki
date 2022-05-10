## After network is connected
1. On Real Robot terminal: `roslaunch jackal_navigation amcl_demo.launch map_file:=/home/administrator/mymap.yaml`
-  ACML is successfully lunched then the terminal gives you `odom received`
![image](https://user-images.githubusercontent.com/52179017/167687024-d6a3154f-d64e-4a24-92f0-891ca67782c1.png)

2. On Laptop terminal: `roslaunch jackal_viz view_robot.launch config:=localization`
- Successfully lunched :
![image](https://user-images.githubusercontent.com/52179017/167687350-c9f1bbc0-3209-4623-ab43-c77536910202.png)

3. on the Rviz,use `2D pose estimate` to let robot know where it is 
<div style="width: 60%; height: 60%">
   ![image](https://user-images.githubusercontent.com/52179017/167687784-de23c31a-c37b-4d2b-8c54-ade9fc80b44b.png)
</div>
 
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




