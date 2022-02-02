# User defined weld torch:
## User inputs:
1.  Spatial description of the path made by the weld torch

![image](uploads/93f4eccaea6a9b7c0fb6eda2e2b776ab/image.png)

2.  Velocity history of the weld torch

![image](uploads/cf4d6e9ebe6a3b66e58b8557b458af67/image.png)

3.  On/off time history of the weld torch

![image](uploads/8241aaf8fac18b3fdfe2714b73961815/image.png)

## Algorithm:

1.  User sets weld torch velocity history of torch - **(ds/dt, t)**
1.  User sets positional coordinates **x** for weld torch
1.  User sets normal **n** vectors for each coordinate and the initial direction vector **v0** for the first coordinate
1.  Compute direction vector at each coordinate **v_i** = **x_i** - **x_i-1**
1.  Compute **t** x **n** at each coordinate
1.  Compute (s-t) profile by integrating (ds/dt - t) data
1.  Compute **dS** for each coordinate using Using **v** 
1.  Compute **S** at each coordinate by integrating **dS** 
1.  For each **S** interpolate **t** using (s-t) profile
1.  Map **t** at each positional coordinate, giving **n**-**t**, **V**-**t**, **x**-**t**
