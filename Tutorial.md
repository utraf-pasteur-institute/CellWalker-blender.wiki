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

</p>

Next, we will make sure that the GPU is available.

<p align="center">
<img width="700"  src= "https://github.com/utraf-pasteur-institute/CellWalker-blender/assets/40121093/9afc7f1b-e5f0-45d4-8096-a110d963b196">
</p>


