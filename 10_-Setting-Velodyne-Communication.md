## Laptop Communication 
* Setup the `Ethernet Network` as following : 

![](file:///home/carl/Pictures/Screenshot%20from%202022-05-06%2012-25-06.png)


## For communication with Jackal 
* Network Sensor>IP Address: 192.168.1.201 --> 192.168.131.1
* Network Sensor>Network Mask: 255.255.255.0
* Network Sensor>Gateway: 192.168.131.1 (unless you have specific internet gateway such as the Clearpath Base Station that is connected to internet)
* Network Sensor>MAC: Don't Change. Leave as is
* Host Destination>IP Address: 255.255.255.255 (Full network broadcast of Velodyne data) --> 192.168.131.1