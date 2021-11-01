Follow instruction :[devl-mapping-module](https://github.com/rachelhson/devel-mapping_module)
1. Check network communication : `rostopic echo /tf`
2. on Robot terminal:`roslaunch jackal_navigation gmapping_demo.launch`
* If you see `odom received!` you are good

3. on Laptop terminal: 
`roslaunch jackal_viz view_robot.launch config:=gmapping`
