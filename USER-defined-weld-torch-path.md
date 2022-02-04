## General Setup:

![image](uploads/e19fa291c3c84fd8090f4a3d2923869c/image.png)

## User inputs:
1.  Spatial description of the path made by the weld torch

![image](uploads/d0efd23f75071859c7a5b86289bd9c24/image.png)

```
# Initial direction of weld torch
gui_torch_dir0=[[1.,0.,0.]]

# XYZ Coordinates of torch path (example here describes a circle in Z-X plane @y=40)
gui_torch_path_torch = [[ 0.00000000e+00,  4.00000000e+01,  1.59154943e+01],
       [ 9.35489284e+00,  4.00000000e+01,  1.28759054e+01],
       [ 1.51365346e+01,  4.00000000e+01,  4.91815822e+00],
       [ 1.51365346e+01,  4.00000000e+01, -4.91815822e+00],
       [ 9.35489284e+00,  4.00000000e+01, -1.28759054e+01],
       [ 1.94908592e-15,  4.00000000e+01, -1.59154943e+01],
       [-9.35489284e+00,  4.00000000e+01, -1.28759054e+01],
       [-1.51365346e+01,  4.00000000e+01, -4.91815822e+00],
       [-1.51365346e+01,  4.00000000e+01,  4.91815822e+00],
       [-9.35489284e+00,  4.00000000e+01,  1.28759054e+01]]

# n vector giving the Orientation of torch associated to the above path. 
# (example describes weld torch oriented perpendicular to Z-X plane)
gui_torch_pathNormals_torch=[0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.],
       [0., 1., 0.]]

# tau x n Vector is computed automatically
```

2.  Velocity history of the weld torch

![image](uploads/cf4d6e9ebe6a3b66e58b8557b458af67/image.png)

```
gui_torch_dsdt=[[ 0.        ,  0.        ],
       [ 1.        ,  1.67      ],
       [ 4.        ,  1.67      ],
       [ 6.51      ,  1.67      ],
       [65.13523952,  1.67      ],
       [65.14523952,  0.        ],
       [65.15523952,  0.        ],
       [66.        ,  0.        ]]
```

3.  On/off time history of the weld torch

![image](uploads/8241aaf8fac18b3fdfe2714b73961815/image.png)

```
# On/off profile
gui_torch_beam=[[ 0.        ,  0.        ],
       [ 1.        ,  1.      ],
       [65.14523952,  1.        ],
       [66.        ,  0.        ]]
```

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
Imagine a point P(x,y,z) defined in the Cartesian coordinate system. An observer has defined an arbitrary orthogonal coordinate system (t,n,txn). The point P can be expressed in either coordinate system readily.

![image](uploads/742f94ed435bffcc095d025b3f55195d/image.png)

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