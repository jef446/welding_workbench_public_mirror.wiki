# User defined weld torch:
## User inputs:
1.  Spatial description of the path made by the weld torch

![image](uploads/93f4eccaea6a9b7c0fb6eda2e2b776ab/image.png)

2.  Velocity history of the weld torch

![image](uploads/cf4d6e9ebe6a3b66e58b8557b458af67/image.png)

3.  On/off time history of the weld torch

![image](uploads/8241aaf8fac18b3fdfe2714b73961815/image.png)

## Algorithm for specifying path - time:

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


## Algorithm for computing heat flux:

![image](uploads/b0e4fcc5844b0e21a29f8e75b6d0fd17/image.png)

Loop through time steps:
Define Q field:
1.  Extract global (X,Y,Z) coordinates of node inside mesh
1.  


## Coordinate transformations:
Imagine a point P(x,y,z) defined in the Cartesian coordinate system. 

P = [a1, a2, a3]{U}
P = [a1, a2, a3][[1, 0, 0],[0, 1, 0],[0, 0, 1]]

This point can be defined within the local (weld torch) coordinate system.

P = [b1, b2, b3]{V}
Note that {V} = {[tau vector]|[n vector]|,[txn vector]}

tau vector -> is the direction vector computed from user defined weld torch positions
n vector -> is the normal (orientation) vector that is user defined
tau x n vector -> is computed from tau and n

Thus, if you want to find the [b1, b2, b3] vector, which gives the transformation into the local coordinate axes, you simply equate the expressions for point P in both coordinate systems:

P(x,y,z) = P(tau,n,tau x n)
[a1, a2, a3]{U} = [b1, b2, b3]{V}

[b1, b2, b3] = [a1, a2, a3]{U}{V}^-1

We utilise this relationship in order to locate the position of any node relative to the position of the heat source at any instance. 