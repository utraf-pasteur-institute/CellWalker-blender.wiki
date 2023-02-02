## Surface area and volume
The volume or surface area of multiple selected objects can be calculated and saved to a .CSV file in a chosen folder. It is advised to select a closed mesh with no holes for correct calculations. 

## Cross-section tool
Making cross-sections of an object requires a centerline along which the cross-sections can be created. The cross-sections are created perpendicular to the centerline. The centerline comprises of equidistant points which provide the location to create cross-sections.<br>
To create a centerline, first define the distance between cross-sections. The units will be same as those used in the loaded object. Then turn on the 'Edit' mode in blender (check drop-down menu in top-left corner of the scene window). Then select any two points to indicate the direction of the centerline. Use 'Shift' for selecting more than one points on the mesh. Once two points are selected, click create center-line button in the CellWalker add-on. A centerline object will be created.<br>
With centerline object created, turn on the object mode again. Select the properties of the cross-sections that you would like to calculate. Then select the folder in which the output should be saved. The output file will be a .CSV file.<br>
Now, in the object list, select the centerline and the object to be cross-sectioned (use 'Shift' for selecting more than one objects). Click on the 'Calculate and Save' button in the CellWalker-addon. The calculated properties of all cross-sections will be saved in the indicated folder. Along with this, a new collection will be created in the object list which holds objects of the cross-sections.

## Distance 
Two types of distances can be calculated between selected vertices/point on a mesh- Dijkstra distance and Straight distance.<br>
Dijkstra distance is the length of the shortest path on the mesh between the selected points.<br>
Straight distance is the Euclidean distance between the selected points.<br>
As for the centerline creation, selection of vertices for distance calculation must also be done in the Edit mode.

## Skeletonize
This tool generates a skeleton for a selected object using the Kimimaro algorithm (https://github.com/seung-lab/kimimaro). The skeleton will be created as new object in the object list. The skeleton can also be exported to a .OBJ file in a selected folder.

## Angular Distribution 
This tool describes the distribution of vertices of one object (Organelle) with respect to the centroid of another object (Cell). The distribution of vertices is given in terms of average and standard deviation of angles between vectors A and B-<br>
A: 'Centroid of cell' to 'Reference vertex in Organelle'<br>
B: 'Centroid of cell' to 'Vertex in Organelle'.<br>
This distribution can be useful to describe distribution of sub-cellular organelles in the cell.