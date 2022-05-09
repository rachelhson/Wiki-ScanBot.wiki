## Laptop Communication   1. Set your computer to an address in the 192.168.1.x range (eg. 192.168.1.99).
    2. In a web browser, enter the LIDAR's IP address. By default, it is 192.168.1.201.
    3. Set the Host (Destination) IP address to that of the robot (typically 192.168.131.1). Click "Set." This prevents the LIDAR from broadcasting its data to the entire network, which can severely cripple communications.
    4. Set the Network (Sensor) IP address to 192.168.131.20 (or something in the LIDAR IP address range). Set the gateway to the IP address of the robot (typically 192.168.131.1). Click "Set."
    5. Click "Save Configuration." Navigate to the "system" tab, and click "Reset System" to reboot with the new IP address
* Setup the `Ethernet Network` as following : 
![Screenshot from 2022-05-06 12-25-06](https://user-images.githubusercontent.com/52179017/167174326-3e7fa05e-4bbe-4f30-bac0-ff4defd7795e.png)

* Then open web browser, then connect to `192.168.131.1`
![Screenshot from 2022-05-06 12-32-31](https://user-images.githubusercontent.com/52179017/167174526-ab441f7a-6f06-4884-83d6-c5937b627ac8.png)

## Velodyne communication with Jackal 
Set the LIDAR IP Address  The IP address, and other settings on the LIDAR, may be set via its web interface.
    1. Set your computer to an address in the 192.168.1.x range (eg. 192.168.1.99).
    2. In a web browser, enter the LIDAR's IP address. By default, it is 192.168.1.201.
    3. Set the Host (Destination) IP address to that of the robot (typically 192.168.131.1). Click "Set." This prevents the LIDAR from broadcasting its data to the entire network, which can severely cripple communications.
    4. Set the Network (Sensor) IP address to 192.168.131.20 (or something in the LIDAR IP address range). Set the gateway to the IP address of the robot (typically 192.168.131.1). Click "Set."
    5. Click "Save Configuration." Navigate to the "system" tab, and click "Reset System" to reboot with the new IP address

* See detail communication with clearpath -> [veoldyne_connection_issue_with_jackal.pdf](https://github.com/rachelhson/Wiki-ScanBot/files/8653009/veoldyne_connection_issue_with_jackal.pdf)
