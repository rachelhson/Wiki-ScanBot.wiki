Welcome to the experiment-scan-robot wiki!

### For network setting
1. Jackal ethernet 192.168.131.1 - `ssh administrator@192.168.131.1` password:`clearpath`
2. `wicd-curses` command to connect wireless
3. get wireless IP address : xx.xxx.xx.xxx
4. <<Before remove ethernet cable>> open another terminal `ssh administrator@xx.xxx.xx.xxx - to check the wireless connection is established. 
5. For ROS communication, laptop configuration change (1) in `vim remote-jackal.sh` and change the master and laptop IP address
<<remote-jackal.sh>>
```
export ROS_MASTER_URI = xx.xxx.xx.xxx
export ROS_IP = find from the command `ifconfig`
```

6. laptop configuration change (2) cd/etc > sudo vim hosts : update ip address for `CPR-J100-0383`
7. `source remote-jackal.sh` 
8. check communication using `rostopic echo /tf`

