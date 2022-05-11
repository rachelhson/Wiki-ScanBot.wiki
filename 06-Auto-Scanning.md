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
   - e.g., SET ROS_IP = xxx.xx.xxx.xxx
3. Check `rostopic echo /tf`, but the data is not coming in 
   * tip. if the `rostopic` throw the error, close the window and redo from `SET` 
      procedure. 
5. Check `rostopic echo /tf` is running!
6. `rosrun scanning_module extended_subscriber`

## Tips for error made in Window System 
* window 11 after `catkin_make`
* source `/devel/setup.bat` using this command `set ChocolateyInstall=c:\opt\chocolatey&& c:\catkin_ws\devel\setup.bat`
* when ROS Command window seems not working properly, source it again e.g., visual studio enterprise case - `C:\Windows\System32\cmd.exe /k "C:\Program Files (x86)\Microsoft Visual Studio\2019\Professional\Common7\Tools\VsDevCmd.bat" -arch=amd64 -host_arch=amd64&& set ChocolateyInstall=c:\opt\chocolatey&& c:\opt\ros\melodic\x64\setup.bat`