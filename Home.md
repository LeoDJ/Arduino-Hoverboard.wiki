Welcome to the Arduino-Hoverboard wiki!
# Introduction
You can get "Hoverboard" parts pretty cheap and easy. I for myself know some people who threw theirs away, simply because the cast aluminum brace broke in the middle, or because the gyro sensor boards got bricked (another story).

But nonetheless the "scraps" still contain two 350W 3-phase brushless motors with hall effect sensing, a corresponding motor driver, a 150 Wh 36V Li-Ion Battery, two gyro boards and some LEDs and stuff.

Thanks to the amazing work of [Drew](https://github.com/addibble), who completely [reverse engineered](http://drewspewsmuse.blogspot.de/2016/06/how-i-hacked-self-balancing-scooter.html) the protocol between the gyro boards and the motor controller, you can manually drive the motors using basically any Arduino and use them to move your project of desire.