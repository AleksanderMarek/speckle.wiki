Welcome to the speckle!

This project aims at enabling realistic rendering of experimental setups for digital image correlation (DIC) through combination of generation of synthetic speckle pattern images and realistic rendering of experimental setups with blender.

A simple example is shown below, a speckled specimen is observed with four cameras: a perpendicular one, a cross camera focused on the specimen plane and two cameras focused on the through-thickness plane as shown below:

<img src="https://user-images.githubusercontent.com/7137488/224662495-ca3f15ad-db48-4c8e-bf5a-8f8be0e888a1.png" width="600"/>

Below a view from each camera is presented:

<img src="https://user-images.githubusercontent.com/7137488/224663708-401985cd-33f0-4e11-9896-d7cacdd7f6ee.png" width="600"/>

The rendered images can be there used with DIC to simulate real experiments and methodically design image-based tests:
<img src="https://user-images.githubusercontent.com/7137488/222268507-78c53a05-1716-4979-82fc-61c67016203f.png" width="600"/>

The images can be analysed in either two independent stereo configuration or multi-camera setup where data from each stereo pair is placed in world coordinate frame to give data-rich representation of the experiment

Use of blender enables to account for such factors as lighting, reflective properties of specimen, limitation in optical access (e.g. due to enclosures), depth of field and distortion of lenses or uncertainties in cameras position (imperfect stereo calibration).

At the moment the project uses blender python API (bpy) and packages it into high level functions that set up the scene. Additionally, a *.blend file is saved so that the scene can be fine-tuned using blender's GUI.

A similar idea was described by Rohe and Jones and the details can be found in:

Rohe, D. P. and E. M. C. Jones (2021). "Generation of Synthetic Digital Image Correlation Images Using the Open-Source Blender Software." Experimental Techniques 46(4): 615-631.
	
