
### Instruction :
- These codes operate on Jetson Nano
- Give permission to Arduino `sudo chmod a+rw /dev/ttyACM0`
- Upload `.ino` file first `arduino --port /dev/ttyACM0 --upload /home/jetbot/Arduino/actuator/actuator`
- then `rosrun rosserial_python serial_node.py _port:=/dev/ttyACM0` - activate subscriber,publisher
### Testing the code : 
- publish `rostopic pub /actuator_height std_msgs/Int32 3` :move linear actuator 3 second
- punlish `rostopic pub /scan_finish std_msgs/Bool True` : move linear actuator to the original position
- See the subscriber `rostopic echo /extended` `rostopic echo /retracted`