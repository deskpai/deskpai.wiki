In Wayland Display, you will see a notification message like below:

![Screenshot from 2024-12-11 14-11-56](https://github.com/user-attachments/assets/c2d00df1-c433-4c72-b6e9-6942476ae7d6)

To switch it to XOrg, there are several ways.

One way is to follow the instruction in the message. It is like:

![](https://itsfoss.com/content/images/wordpress/2017/10/switch-wayland-xorg-800x382.jpeg)

Another way is to edit `/etc/gdm3/custom.conf`.

![wayland_2_xorg](https://github.com/user-attachments/assets/77e576a3-89ef-4e83-a76b-377819f83287)


Comment out the line `WaylandEnable=true` and reboot.(Note: You need to have sudo or root permission to edit the file.)