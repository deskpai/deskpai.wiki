In Wayland Display, you will see a notification message like below:

![Screenshot from 2024-12-11 14-11-56](https://github.com/user-attachments/assets/c2d00df1-c433-4c72-b6e9-6942476ae7d6)

To switch it to XOrg, there are several ways.

One way is to follow the instruction in the message. It is like:

![](https://itsfoss.com/content/images/wordpress/2017/10/switch-wayland-xorg-800x382.jpeg)

Another way is to edit `/etc/gdm3/custom.conf`.

![Screenshot from 2024-12-11 14-18-26](https://github.com/user-attachments/assets/ef6400cc-cba8-4f3a-99cf-5e1cd384acba)

Comment out the line `WaylandEnable=true` and reboot.(Note: You need to have sudo or root permission to edit the file.)