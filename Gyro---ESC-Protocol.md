# Reverse engineering
I started reverse engineering the protocol between the two gyro boards and the main motor controller board by hooking the cable up to an oscilloscope.  
The pinout was quite obvious after probing around a little bit. GND and Vcc were found quickly enough and the other two mystery pins seemed some form of data pins. The first looked like data coming from the gyro and the second like data from the controller (it stayed active after unplugging the gyro board).  
Now I looked at the data. It looked like serial data, but no standard baud rate would decode it correctly. I calculated the correct baud rate based on the shortest high-time (38µs) which resulted in a weird baud rate of 26315. But even then it didn't decode properly.  
I gave up and googled around a lot and finally i found the [awesome blog post](http://drewspewsmuse.blogspot.de/2016/06/how-i-hacked-self-balancing-scooter.html) from Drew, who already put a lot more work into it and he found out, that they used serial data with 9N1 (9 data bits and 1 stop bit, no parity), which is even weirder. Sadly my oscilloscope didn't support 9 bit serial decoding, so I had to hook up my logic analyzer. I looked into his Arduino code and verified, that his data pattern corresponds with my received data pattern, which it did.

# Results
## Connector Pinout
Pin | Color | Description
---|---|---
1 | Black | GND
2 | Green | Data from gyro
3 | Yellow | Data from controller
4 | Red | Vcc (14.4V)



## Data frame

Byte | Value | Description
---|---|---
0 | 0x100 | Packet header
1 | 0x088 | low byte of speed value (example for -888)
2 | 0x0FC | high byte of speed value (example for -888)
3 | same as 1 | repeat byte 1
4 | same as 2 | repeat byte 2
5 | 0x055 | immobile value (0x055 = activated, 0x0AA = immobile)

![gyro data frame](https://raw.githubusercontent.com/LeoDJ/Arduino-Hoverboard/master/documentation/gyro_data-frame.png)






(Sources: information used in this page are mostly taken from [Drew's reverse engineering blog post](http://drewspewsmuse.blogspot.de/2016/06/how-i-hacked-self-balancing-scooter.html))