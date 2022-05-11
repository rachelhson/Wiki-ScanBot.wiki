Follow instruction :[devl-mapping-module](https://github.com/rachelhson/devel-mapping_module)
1. Check network communication : `rostopic echo /tf`
2. on Robot terminal:`roslaunch jackal_navigation gmapping_demo.launch`
* If you see `odom received!` you are good

3. on Laptop terminal: 
`roslaunch jackal_viz view_robot.launch config:=gmapping`
*make sure your terminal sourced e.g., `source remote-jackal.sh`

4. After finishing mapping, save the map using 
`rosrun map_server map_saver -f mymap_xxxx` on another terminal window on laptop
5. Check the map file is created `mymap_xxxx.yaml` and `mymap_xxxx.pgm`
6. copy the map to the robot for further step using the command (use the laptop terminal which the robot master is sourced)
- `$ scp cfl_110121_R4.pgm administrator@10.152.16.137:`
- Example : 
![image](https://user-images.githubusercontent.com/52179017/167685931-2603feb5-befc-4642-90ad-aa013bdeda4b.png)

7. Ready to move to the [AMCL Localization](https://github.com/rachelhson/Wiki-ScanBot/wiki/03-AMCL-Localization)

