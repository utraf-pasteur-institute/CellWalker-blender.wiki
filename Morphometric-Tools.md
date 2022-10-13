
![](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/src/Morphom_tools.png) 
<div align="center"> <b fontWeight: 'bold'> Semi-automatic segmentation module. </b> Pipeline followed to segment microscopy images, the first part corresponds to the generation of the training and testing data set. The IPython notebooks gather the image sequences of a microscopy volume an takes it as input. With the image sequence the use should also provide the corresponding mask for the CNN training. Once the dataset is trained, it is used in the inference to predict the desired segmentations in all the volume. </div> 

## Surface area and volume
The volume or surface area of any mesh or subsection can be calculated by selecting the region in Blender. However, only a closed mesh with no holes can be used to calculate the volume. For this reason, all objects selected are closed before calculating surface area. 



