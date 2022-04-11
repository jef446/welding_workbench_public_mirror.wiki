# Software pre-requisites

At the time of release, the main pre-requisites are:

*  [Salome-Meca 2019](https://code-aster.org/IMG/pdf/sm2019_ubuntu18_install.pdf) - For model generation and FE solution
*  Zenity - For basic setup and initialisation of tool
*  Python3.8.10 and above - QT5, numpy, pandas, matplotlib (for pip install see [requirements.txt](https://gitlab.cs.man.ac.uk/mbgm6aab/weldingworkbench/blob/master/GUI/requirements.txt))

# Supported Operating Systems

*  Linux Ubuntu 20+
*  Windows 10+ (Via Windows Subsytem for Linux only) 

# Getting started
The following steps need to be taken to ensure that you can run the Welding Workbench properly:
1.  Cloning the source repository
1.  Setup up your local machine with Python 3
1.  Installing Python library pre-requisites
1.  Installing Salome-Meca 2019 
1.  Running the Welding Workbench

### Cloning the source directory
Make sure you request permission for access to the GitLab repository. If you are not a member of the University of Manchester, you may need to request a guest account for the University of Manchestr GitLab system. Please contact the [SINDRI partnership](https://www.sindri-partnership.ac.uk/contact/) for details.

Be sure to keep up to date with the latest developments and pull the repository regularly.

*  `git clone https://gitlab.cs.man.ac.uk/mbgm6aab/weldingworkbench.git`
*  `git checkout v0.1.1`
*  `git pull`

### Installing Python
You only need to do this once
*  `sudo add-apt-repository ppa:deadsnakes/ppa`
*  `sudo apt install python3.8`
*  `/usr/bin/python3.8 -m pip install virtualenv`

### Setting up Python packages
You only need to do this once, but remember to activate your virtual environment everytime you run the Welding Workbench.
*  `cd weldingworkbench/GUI`
*  `/usr/bin/python3.8 -m virtualenv venv` 
*  `source venv/bin/activate`
*  `./venv/bin/python3 -m pip install -r requirements.txt`

### Installing Salome-Meca 2019

The Welding Workbench utilises the platform Salome-Meca 2019 in order to build meshes and run simulations. Instructions for how to install this are found [here](https://code-aster.org/IMG/pdf/sm2019_ubuntu18_install.pdf)

### Running the Welding Workbench
Remember to activate your virtual environment to ensure the correct python packages are used
*  `cd weldingworkbench`
*  `./runWeldingWB.sh &`

Please take a look at our brief tutorial Workbench and its basic features: ![SINDRI_WeldingWB_tutorial](uploads/2371ff374ff8fab90365542f18ee5f5e/SINDRI_WeldingWB_tutorial.mp4) on the Welding 


<!---
# User defined weld torch path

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

At any instance in time, if we know the position of the heat source in global coordinate system, and we know the orientation and direction of the heat source, we can use this to help us define the heat flux in the specimen.

So at each instance in time, we transform the nodal coordinates of the specimen mesh into the local coordinate system. Then, we compare the position relative to the heat source location in order to determine the geometric distribution of heat using the chosen heat source definition, e.g. Goldak

--->