## Laptop Communication 
* Setup the `Ethernet Network` as following : 
![Screenshot from 2022-05-06 12-25-06](https://user-images.githubusercontent.com/52179017/167174326-3e7fa05e-4bbe-4f30-bac0-ff4defd7795e.png)

* Then open web browser, then connect to `192.168.131.1`
![Screenshot from 2022-05-06 12-32-31](https://user-images.githubusercontent.com/52179017/167174526-ab441f7a-6f06-4884-83d6-c5937b627ac8.png)

## For communication with Jackal 
* Network Sensor>IP Address: 192.168.1.201 --> 192.168.131.1
* Network Sensor>Network Mask: 255.255.255.0
* Network Sensor>Gateway: 192.168.131.1 (unless you have specific internet gateway such as the Clearpath Base Station that is connected to internet)
* Network Sensor>MAC: Don't Change. Leave as is
* Host Destination>IP Address: 255.255.255.255 (Full network broadcast 
[veoldyne_connection_issue_with_jackal.pdf](https://github.com/rachelhson/Wiki-ScanBot/files/8652986/veoldyne_connection_issue_with_jackal.pdf)
of Velodyne data) --> 192.168.131.1