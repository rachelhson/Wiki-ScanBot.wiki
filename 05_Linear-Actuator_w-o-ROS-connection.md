This wiki is for linear actuator without ROS connection(for testing linear actuator operation)

Use Code for extend => [arduino_code](https://github.com/rachelhson/devel-linear_actuator/blob/a9035f52c7f7818ec81b553042682da162531920/arduino/actuator/non_ros_code/extend.ino)

1. Give permission to Arduino `sudo chmod a+rw /dev/ttyACM0`
2. Upload `.ino` file first `arduino --port /dev/ttyACM0 --upload /home/jetbot/Arduino/actuator/actuator`
