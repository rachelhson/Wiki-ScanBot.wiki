# Guideline to use ROS in window machine 
1. Network setting to `ROS MASTER` 
2. Window > View advanced system settings> Environment Variables 
   - change `ROS IP` and `ROS_MASTER_URI` in `System variables`
   - Go to `C:\Windows\System32\drivers\etc` modify `hosts` and update `ROS_MASTER`
     * make sure these items are active on the `hosts` file.
   ```
	127.0.0.1       localhost
	::1             localhost
	10.152.31.61    CPR-J100-0383
   ```
   - For window comand for `ROS_IP` `ipconfig`> `IPv4 Address`

   AND 
   
   - create `.bat` file and use command `SET`
   - e.g., SET ROS_MASTER_URI= xxx.xxx.xxx
           SET ROS_IP = xxx.xx.xxx.xxx
3. Check `rostopic echo /tf`, but the data is not coming in 
   * tip. if the `rostopic` throw the error, close the window and redo from `SET` 
      procedure. 
5. Check `rostopic echo /tf` is running!