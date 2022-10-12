## Dependencies

* Cellwalker was build in Blender 3.2.2 (It requires Blender ≥ 2.8)
* It also requires python 3.10 (Should be the same version of Blender Python Interactive Console)

## Installing

The CellWalker setup was tested using <a href="https://www.anaconda.com/" target="_blank">Anaconda Python</a> distribution. But it should be possible to use other python distributions as well.<br><br>

Clone the GitHub repository to your local system and browse to the downloaded folder from a command line (for linux) or using Anaconda Prompt (for windows)

Create an environment with Python 3.10 (according to the python version of Blender).
```
conda create --name cellWalker python=3.10
```

Activate the newly created environment
```
conda activate cellwalker
```

Install dependencies using requirements.txt file.
```
pip install -r requirements.txt
```

You should download files in order to set up Blender with a external python IDE (in our case Pycharm). 
</p> Help:</p>

* The instruction can be found in https://b3d.interplanety.org/en/using-external-ide-pycharm-for-writing-blender-scripts/
* The files can be found in https://github.com/Korchy/blender_autocomplete

Browse to the 'src' folder of the cloned repository and run the python script as follows.
```
python start_blender.py
```
The above command will launch Blender controlled by the Python script.  In Blender text editor click in “New” button to create a new file. Write the following script, replacing _PATH_ with the PyCharm script path (__init__.py)
```
import bpy
import os
 
filename = os.path.join("_PATH_", "__init__.py")
exec(compile(open(filename).read(), filename, 'exec'))
```
The above command will launch the CellWalker as a panel in the UI interface of Blender as shown below.

![Cellwalker window in blender](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/src/cellwalker_blank.png)
<div align="center">**Semi-automatic segmentation module.** Pipeline followed to segment microscopy images, the first part corresponds to the generation of the training and testing data set. The IPython notebooks gather the image sequences of a microscopy volume an takes it as input. With the image sequence the use should also provide the corresponding mask for the CNN training. Once the dataset is trained, it is used in the inference to predict the desired segmentations in all the volume.</div> 

</p>

All morphometric functionalities of CellWalker are accessible through this single window. Each tab in this panel is named accordingly. For example, the tab named Skeletonize contains all the functions related to skeletonization of 3D objects, such as- building, saving and opening skeletons, measurements on the skeletons etc.
