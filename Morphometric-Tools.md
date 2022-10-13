
![](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/src/Morphom_tools.png) 
<div align="center"> <b fontWeight: 'bold'> 3D reconstruction and morphometric analysis of a cell. </b> After the three-dimensional reconstruction of a sample, Cellwalkers tools are used to measure elongations, volumes, areas, lengths, and organelle distribution. </div> 

## Surface area and volume
The volume or surface area of any mesh or subsection can be calculated by selecting the region in Blender. However, user should select a closed mesh with no holes to calculate the volume. The algorithm would closed all selected objects for this operation before calculating surface area or volume. 

## Centerline and cross-section 
These tools work cooperatively to collect information from the object under study. The center line is created between two selected nodes in Blender and serves as a guide to create evenly spaced cross sections. The tool also allows to export a .csv file containing the elongation, convexity, cross-sectional area, major and minor axis.

![](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/src/cros.png) 
<div align="center"> <b fontWeight: 'bold'> Cross-sectional options </b> </div>

## Angular distribution 
This tool calculates the angle distribution of voxels in one or more objects. The angle is calculated taking the mean angle formed among each voxel of a selected object and two fixed points. The first fixed point is the center point of any selected structure, and the second fixed point is a random voxel coordinates of the object which distribution we desire to know. 

![](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/src/angular.png) 
<div align="center"> <b fontWeight: 'bold'> Angular 3d distribution principle </b> </div>


