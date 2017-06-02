# Reverse engineering




# Data frame

Byte | Value | Description
---|---|---
0 | 0x100 | Packet header
1 | | low byte of speed value
2 | | high byte of speed value
3 | same as 1 | repeat byte 1
4 | same as 2 | repeat byte 2
5 | 0x055 | immobile value (0x055 = activated, 0x0AA = immobile)  

(example values for a speed of 1000) TODO







(Sources: information used in this page are mostly taken from [Drew's reverse engineering blog post](http://drewspewsmuse.blogspot.de/2016/06/how-i-hacked-self-balancing-scooter.html))