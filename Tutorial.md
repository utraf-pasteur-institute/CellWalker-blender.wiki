# **CellWalker example**

## **1. Dataset**

## **2.	Image Segmentation** 

### **2.1. Pre-processing mask** 
> **2.1.1. Getting Set Up:**

We start with the pre-processing mask notebook. Mounting the drive working space of Google Drive on your runtime using an authorization code. For visualization purposes, non-variable parts of the code are hidden. To see the codes in each section, make a double click. 
<p align="center">
<img src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/af5ea342-8700-49bb-9de2-a27abe6ba18b">
</p>

To mount our Google drive account we run that cell, click on connect with google drive, and open our account. Once mounted, your files can be browsed on the left-hand side panel.

<p align="center">
<img src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/e056fa5a-c406-43cc-aa8a-931b10f2fb91">
</p>

We set the notebook and downloaded the demo example. You can also download the example dataset from the Zendo page, or you can also upload it to your drive account manually in [Zenodo](https://zenodo.org/record/7635510). Also make sure to create the next folders _/content/drive/MyDrive/chiaraZurzoloLab/CellWalker_iPythonNotebooks/for_CellWalker_paper/Flavia_axon_segmentation/_ to use the defaults paths in the notebooks. Otherwise, you will need to change the next paths.

<p align="center">
<img width="372" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/f5900807-f88b-4dd2-a3d5-80fcc0f99fdc">
</p>

> **2.1.2. Input image/mask directories:**

Next, we need to provide the directory for the images and masks. The next cell will sort the images and masks. Type the directories that contain the image and masks folders. 

<p align="center">
<img width="452" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/88809a75-da0a-47f7-ab8b-3598a6fd252d">
</p>

We will process the masks by detecting the edges, dilating them, and subtracting the dilated edges from the mask. This will make it easier to separate the membrane from the interior of the cell. Those eroded masks will be used in the output directory. 

<p align="center">
<img width="700" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/041d0c22-f7fd-4e7f-a47d-cd34af42a805">
</p>

We will make use of the inverse process to detect the membrane of the cells. The membrane mask will be stored in their respective output dir. 

<p align="center">
<img width="700" alt="image" src="https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/51675cae-7532-4620-b7e8-c7a07ede851c">
</p>

### **2.2.	Image segmentation 2D UNET ** 

We will continue with the segmentation convolutional neural network. First, we will set up the workspace by mounting google drive, establishing the hide show functions, installing the packages for segmentation, augmentation, setting TensorFlow and importing and checking the packages.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/b8db6ecc-2093-434e-8da9-4eb4a6f3827f">
</p>

Next, we will make sure that the GPU is available.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/9afc7f1b-e5f0-45d4-8096-a110d963b196">
</p>

And define the data loader and augmentation functions which are necessary for both training and inference.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/eab28bc9-49cd-435b-b8ee-cb27a003854b">
</p>

To set the input and pre-processing, a set of training images along with corresponding segmentation masks are used to train the model to determine segmentation masks for new images. Both are provided as images_dir and masks_dir variables, and they should contain the same number of corresponding images. We sort them, and you can see a random example in the notebook.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/17e3273f-8b0f-4fcb-97bc-e1d2afe7ffdf">
</p>

Next, the input images are split in three sets. The train set is used to train the model. Validation set is used to evaluate the model performance during the training stage. The test set is kept aside for an additional independent evaluation of the stored model. The fractions of test and validation sets can be given with the variables Test_fraction and Validation_fraction. To randomize the selection, you can use a random_seed.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/b83d5342-968e-488b-a9a1-0cfdfccf97dc">
</p>

Later we will check the unique pixel values in the masks and define the Segment_name can be any name which you want to give to your segmented object. The Segment_value should be the intensity value corresponding to that segment. You can choose any non-zero value from the mask's unique values. Or you can also provide multiple comma separated values.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/2f773df2-3477-4727-ad26-c3949e19ff05">
</p>

The next part is to check the label selection in the data before and after the augmentation this is possible thanks to the visualization algorithms.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/69260fa5-98dc-4f6b-adc7-e5e4aac46a6d">
</p>
<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/a47212ad-ee14-4a4e-9999-7e3f2470788d">
</p>

After we can define the U-net parameters you can see what the options for each parameter are and for what they use in the description. For instance, the encoder weights typically consist of multiple convolutional and pooling layers that progressively down sample the input, extracting abstract representations along the way. 

The backbone is the name of a classification model to be used as a feature extractor to build segmentation models. And you have all these options. The batch is the number of samples that will be used in one step and the epochs is the number of trainings that happens on the full training dataset. 

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/4a806998-a1cc-48eb-8020-b2aa3bd4dd1a">
</p>
<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/7db5aae6-87ce-4e9e-8236-d825993c6a9d">
</p>

Here we set the parameters and later create the model. 

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/6b160006-044a-4ecb-a00d-6a9f3c59f8c0">
</p>

We define the output folder for the trained model and set up model callbacks for learning rate scheduling and best checkpoints saving. 

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/eff08829-4999-4ce1-9229-f751f4eeffba">
</p>

And we trained the model. 
<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/99445709-4deb-4ee9-a546-9c7542b9d34f">
</p>

The cell will help you to visualize the results. We can visualize the train and validation iou_score values and the train and validation loss values. If there is a gradual lowering of values for further epochs it may suggest that the training process is proceeding correctly. Sudden jumps in the iou scores or the loss values may indicate unstable learning.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/04a36aa3-be76-47b0-a048-b35637bd46f5">
</p>

Then we can evaluate by loading the test, selecting the name of the segment, and the label values, loading the trained model, and examining some examples.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/aef40947-27c4-40aa-9b0b-5be52c5dda3a">
</p>

For the inference we will also have to select or set the values we want to predict on new images and save predicted masks. You can directly jump to this step if you already have a trained model. The only prerequisite is to compile the same model architecture as before. Just notice that this time we will leave the segment value empty. Finally, after loading the weights, the path of the images, we watch some created masks from some samples, and then test it in all the dataset.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/270e06ab-6e5e-4018-be8c-b6333596f0e5">
</p>

An optional step is to label your masks as RGB. Just select the input and output folder

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/7b8b9494-4db2-434d-833e-e0afc2f4be1a">
</p>

### **2.3. Visualization** 

The notebook 'Segmentation_visualizer.ipynb' offers a user-friendly interface for visualizing segmented 3D image stacks, similar to those produced by the 'Segmentation_CNN_UNET.ipynb' notebook. It provides the capability to export selected segments as 3D objects in the widely supported Wavefront OBJ format.
To ensure you have the necessary modules, follow these steps: Open the terminal, activate the desired environment, and execute the command 'pip install [module_name]'. You will need to select folders for the following:

* 'Non-segmented images': This folder should contain the original non-segmented images in sequential order, preferably in the PNG format. Please note that this image stack is optional and may not be required in all cases.

* 'Segmented images': This folder is expected to contain the corresponding segmented images in sequential order, also preferably in the PNG format. These segmented images should align with the non-segmented images.

For this part we will work with the EM and masks images from the parallel fiber segmentation. 

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/9e43b0b3-ed83-4950-a2bf-ff733f6db279">
</p>

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/0a86030e-0234-4c42-b56f-f0bbc1272b01">
</p>

With the program, you can recolor the segments. This can be done by either selecting a palette of colors or manually entering the hex color code. Once you have chosen the desired color, simply click the 'recolor segment' button. This functionality allows you to recolor multiple objects simultaneously. Make use of the slide bar if you want to go through the 2D serial images.
 
<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/331014cf-e762-49e9-8ded-0fb0975d1a72">

Also, you can perform skeletonization and export them as individual objects. You will need to select the objects you want to skeletonize and export by clicking the checkbox and then ‘skeletonize’ and ‘export OBJ’ button. 

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/118ebf0a-fdb0-441a-833c-518bdb8ccfb9">
</p>

Furthermore, you have the option to visualize the skeleton of the selected segments, providing a comprehensive representation of their structure.

## **3.	Morphological analysis in Blender** 

To perform the morphological analysis in Blender, we need to import the "cellwalker-blender" environment from Anaconda, which should have been installed previously. In Windows the environment should be in the following path: C:\Programs\Anaconda3\environments\cellwalker-blender\lib\site-packages. Importing this path is essential.

To streamline the import of multiple .OBJ files, we can leverage the "importing obj" tool. Simply click on the folder icon to select the directory where your objects are stored. In my case, I will choose the path where I stored the objects generated through my Jupyter notebooks. Alternatively, you can find additional examples of .OBJ files in the GitHub repository.

### **3.1.	Importing objects**

By default, Blender exports objects using its own coordinate system, preserving their position, rotation, and scale. To zoom or fit the objects in the viewer, you can click the 3D cursor at the desired location and press Ctrl+Numpad Dot (.). If you wish to move the object's origin to the center of the object, you can select the object, right-click, and navigate to "Set origin -> Origin to geometry."

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/3e763910-ffc9-487a-8d18-80236651aa4c">
</p>


### **3.2. Surface and volume**

The next tool available is called the "Surface Area and Volume" tool. It calculates the surface area and volume of one or more selected objects using the mesh obtained from the .OBJ file. You can export the measurements as a .csv file by specifying the desired path. This file will contain the object name along with the corresponding surface area and volume values.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/6572e6bb-2e57-4001-91dd-fa172a568ae0">
</p>

### **3.3.	Cross-sectioning and cross-section properties**

Another tool at your disposal is the "Cross-Section" tool. This tool simplifies the process of defining a centerline along which cross-sections are generated. Additionally, it enables the calculation of various geometric properties of the cross-sections, such as area, perimeter, convex area, convex perimeter, equivalent diameter, convexity in terms of area, convexity in terms of perimeter, minor axis length, and major axis length.

To create a centerline, first, define the desired distance between cross-sections. Then, switch to 'Edit' mode in Blender (located in the drop-down menu at the top-left corner of the scene window) and select any two points to indicate the direction of the centerline. You can hold down the 'Shift' key to select multiple points on the mesh. Once two points are selected, click the "Create Centerline" button in the CellWalker add-on. This action will generate a centerline object. Afterward, switch back to object mode.

Next, select the properties of the cross-sections that you want to calculate. Choose the folder where you would like to save the output. The output file will be in .CSV format. Now, in the object list, select both the centerline and the object(s) you want to cross-section (hold down 'Shift' to select multiple objects). Finally, click on the "Calculate and Save" button in the CellWalker add-on. The calculated properties of all cross-sections will be saved in the specified folder. Additionally, a new collection will be created in the object list to store the objects representing the cross-sections. As you can see the CSV file contains the properties for each cross section we selected previously. 

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/086db772-c54b-446b-8f65-34766930656c">
</p>

### **3.4.	Distance Tool**

Regarding the next tool distance, two types of distances can be calculated between selected vertices/points on a mesh- Dijkstra distance and Straight distance. Dijkstra distance is the length of the shortest path on the mesh between the selected points. Straight distance is the Euclidean distance between the selected points. As for the centerline creation, selection of vertices for distance calculation must also be done in the Edit mode.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/64c0cdf3-1f9c-4c5a-b8c2-506a06687a00">
</p>

### **3.5.	Skeletonization**

The skeleton tool generates a skeleton for a selected object using the Kimimaro algorithm. The skeleton will be created as a new object in the object list. The skeleton can also be exported to a .OBJ file in a selected folder. 

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/d0b7a592-0a4b-44d6-aacc-bef04a2c59ba">
</p>

### **3.6.	Angular distribution of objects**

The last tool for Angular distribution describes the distribution of vertices of one object (Organelle) with respect to the centroid of another object (Cell). The distribution of vertices is given in terms of average and standard deviation of angles between vectors A and B- A: 'Centroid of cell' to 'Reference vertex in Organelle' B: 'Centroid of cell' to 'Vertex in Organelle' This distribution can be useful to describe distribution of subcellular organelles in the cells.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/184e9f33-5d3a-47ba-9acb-e65000e6aa08">
</p>
