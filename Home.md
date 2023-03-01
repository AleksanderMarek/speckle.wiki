Welcome to the speckle!

This project aims at enabling realistic rendering of experimental setups for digital image correlation (DIC) through combination of generation of synthetic speckle pattern images and realistic rendering of experimental setups with blender.

A simple example is shown below, a speckled specimen is observed with two cameras: a perpendicular one, and a cross camera at 15 degrees.

<img src="https://user-images.githubusercontent.com/7137488/222268269-047fc024-924c-467e-bc16-59e83b94bc39.jpg" width="400"/>
<img src="https://user-images.githubusercontent.com/7137488/222268310-95cb153c-a5d8-4c4e-8648-f05274cbbe25.jpg" width="400"/>

The rendered images can be there used with DIC to simulate real experiments and methodically design image-based tests:
<img src="https://user-images.githubusercontent.com/7137488/222268507-78c53a05-1716-4979-82fc-61c67016203f.png" width="600"/>

Use of blender enables to account for such factors as lighting, reflective properties of specimen, limitation in optical access (e.g. due to enclosures), depth of field and distortion of lenses or uncertainties in cameras position (imperfect stereo calibration).

At the moment the project uses blender python API (bpy) and packages it into high level functions that set up the scene. Additionally, a *.blend file is saved so that the scene can be fine-tuned using blender's GUI.

A similar idea was described by Rohe and Jones and the details can be found in:

Rohe, D. P. and E. M. C. Jones (2021). "Generation of Synthetic Digital Image Correlation Images Using the Open-Source Blender Software." Experimental Techniques 46(4): 615-631.
	
