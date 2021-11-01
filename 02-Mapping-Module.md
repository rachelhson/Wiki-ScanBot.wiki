Follow instruction :[devl-mapping-module](https://github.com/rachelhson/devel-mapping_module)
1. Check network communication : `rostopic echo /tf`
2. on Robot terminal:`roslaunch jackal_navigation gmapping_demo.launch`
* If you see `odom received!` you are good

3. on Laptop terminal: 
`roslaunch jackal_viz view_robot.launch config:=gmapping`

4. After finishing mapping, save the map using 
`rosrun map_server map_saver -f mymap_xxxx` on another terminal window on laptop
5. Check the map file is created `mymap_xxxx.yaml` and `mymap_xxxx.pgm`
6. copy the map to the robot for further step using the command 
`$ scp mymap_xxxx.yaml administrator@10.152.4.88:/home/carl/ $ cp mymap_xxxx.yaml administrator@10.152.4.88:`

