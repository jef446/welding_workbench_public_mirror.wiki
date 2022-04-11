The current stable release on the master branch is tag v0.1.1

# **Release v0.1.1:**

This release features the following hot fixes made to v0.1:

*  Runtime error for simulations
*  Output error from GUI

## **Known Issues:**
*  simulation fails to launch - permission errors
This can be fixed by changing ownership of the source directory:

`sudo chown -r $USER:USER user_file_path/weldingworkbench`

# **Release v0.1:**

## ***Description of the initial release***

The purpose of this initial release is to act as a prototype or proof of concept for the Welding Workbench. It has the minimum features required in order to demonstrate the capabilities of the tool to facilitate the setup and running of weld residual stress computations. 

At this release, the Welding Workbench can be used to perform a heat source calibration on a single pass linear weld. This includes supporting the user to set up:

*  Compatible meshes 
*  Inputting mandatory material data
*  Setting up command files
*  Launching a simulation
*  Performing post-processing and error computations

The Welding Workbench implements best practice for weld residual stress computation following guidance from relevant ISO standards, engineering procedures, and academic literature.

## **Known Bugs:**
1.  Edge welded beam geometry has a dimension mislabeled in the GUI
1.  Thermocouple data cannot be read unless in a specific format
1.  Runtime errors can occur if .sh scripts in src folder do not have executable permissions.

Further bugs will be identified from user feedback and testing.

## **Current developments:**
***Anticipated features at the next release:***

1.  Architecture update and integration within the [SINDRI Toolbox](https://gitlab.cs.man.ac.uk/mbgm6aab/sindritoolbox)
1.  Toggle between steady state / non-linear analysis for multi-stage heat source calibration
1.  Update to enable metallurgical computations for ferritic materials
1.  Update to enable mechanical computations for residual stress fields