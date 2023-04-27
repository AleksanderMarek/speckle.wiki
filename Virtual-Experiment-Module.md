# Purpose

This module (VirtExp) provides high-level functions to set up blender scene, where
number cameras are looking at a target decorated with a speckle pattern.
The image from each camera can be rendered and calibration file linking two
cameras can be generated.

The rendering engine of blender allows to control number of parameters, such as optics, lighting or camera positions, to inspect, design and improve image-based tests.

At the moment to main purpose of the module is to produce a pair of stereo images of a test specimen, together with stereo-calibration file, where the user has a total control over intrinsics and extrinsincs and therefore can use these data to perform Image Deformation analysis, e.g. using MatchID module FEDef. 

While at the moment it is clear that MatchID's FEDef module leads to better accuracy (see [1] for details), Virtual Experiment Module offers open-source access to image deformation! All that is needed is a set of FE data as a text file and blender will take care of the rest.

Note: At the moment the input to image deformation in VirtExp is consistent with MatchID's input (i.e. mesh file, *.mesh, and deformation files *.csv). In future a FE output converter is planned (e.g. converting Abaqus' *.odb to a viable input).

# Current capabilities
* Insert a FE mesh into the scene, using MatchID's mesh file system
    * Deform the FE mesh using FE results
    * Produce animation in blender of the FE deformation process
* Insert a basic object (flat plate) into the scene for demonstration purposes
* Apply speckle pattern to the surface of the target
    * Control optical properties of the object - the amount of specular and diffusive reflection can be controlled to produce more realistic images
* Insert a basic light source (spotlight)
* Insert a camera
    * Control the resolution, sensor size etc.
    * Control optics, including depth of field
    * Control lens distortions using both radial and tangential components
    * Dedicated methods to align the cameras in 3D space
* Produce stereo calibration file between a pair of cameras (works for MatchID's Multi-cam system as well)

## Currently working but still under testing:
* Adding .stl objects
* Adding 3D geometries instead of flat meshes

# Demonstrators
At the moment, two example files are provided:
1. `example_default_scene.py` in which two cameras (perpendicular and a cross camera at 15 degrees) are set in front of a rectangular plate, to demonstrate a basic scene
2. `example_FEDef.py` in which the same camera configuration is looking at a deforming specimen, whose data is included in the repo. The specimen geometry is based on [2] and produces an interesting deformation field for characterisation of anisotropic metal plasticity models. The demo consist of 5 loading steps, where a tensile force is applied to the top and the bottom grips. The FE Model outputs maximal longitudinal strain of 19% - is this virtual camera good enough to measure this strain around the central cut-out?

# Using the code
For details on the workflow and particular methods please visit the corresponding pages (To be added later)

## Installation

* Clone the repo
* Using bash/windows cmd go to the root folder of the project
* Optionally: create a conda environment
* Install dependencies using `pip install -r requirements.txt`
    * NOTE: Currently Python 3.10.x is required for the bpy API
* Install `speckle` by running `pip install .` in the root folder
* Run one of the examples, e.g. `python examples/example_default_scene.py`
    * A folder called _default_scene_ will be generated containing the rendered images and the blender model that can be inspected in a GUI

# References

[1] Rohe, D. P. and E. M. C. Jones (2021). "Generation of Synthetic Digital 
Image Correlation Images Using the Open-Source Blender Software." 
Experimental Techniques 46(4): 615-631.

[2] Barroqueiro, B., et al. (2020). "Design of mechanical heterogeneous specimens using topology optimization." International Journal of Mechanical Sciences.
	