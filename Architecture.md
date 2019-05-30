# Rapsberry pi

* login: engrais
* password: engrais

1. Top raspberry pi 
   * MAC : b8:27:eb:f4:0b:22
   * IP : 192.168.10.101
   * Deals with the left wheels
2. Second raspberry pi
   * MAC : b8:27:eb:f1:bc:a5
   * IP : 192.168.10.102
   * Deals with the right wheels
3. Third raspberry pi
   * MAC :  b8:27:eb:5c:e9:34
   * IP : 192.168.10.103
   * Deals with LiDAR 1
4. Fourth raspberry pi
   * MAC :  b8:27:eb:7a:c2:74
   * IP : 192.168.10.104
   * Deals with LiDAR 2

# Lidars
1. LiDAR 1, side of the router
   * MAC : 00:06:77:0c:31:92
   * IP : 192.168.10.111
2. LiDAR 2, side of the alim
   * MAC : 00:06:77:0c:31:9a
   * IP : 192.168.10.112

# ROS
* roscore should be started on a device with the following IP address: 192.168.10.200
* global frame : body
* LiDAR 1
  * should be processed by the raspberry pi 3
  * frame: laser1
  * scan topic: /scan1
* LiDAR 2
  * should be processed by the raspberry pi 4
  * frame: laser2
  * scan topic: /scan2    