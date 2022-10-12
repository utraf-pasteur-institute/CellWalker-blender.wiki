The segmentation using the Convolutional neural network (CNN) is made up of four steps: data preparation, learning, testing, and inference. In the data preparation step, the microscopy images and masks are scaled up and then randomly split to learn and test the steps in a ratio of 80:20. To overcome overfitting an augmentation algorithm is applied to the dataset. The augmentation includes transformation steps for rationing, flipping, scrolling, and changing contrast and brightness. For the learning and testing steps, the training and testing dataset respectively are fed into the CNN. CNN's architecture allows to choose among different segmentation models, including vgg16 (Simonyan & Zisserman, 2014), resnet50 (He et al., 2015), inceptionv3 (Szegedy et al., 2015), eficientenetb7, and eficientenetb3 (Tan & Le, 2019). Finally, for the inference phase, the trained CNN can be applied in the desired dataset. The inputs folders, training-testing ratios, augmentation algorithm, and CNN's architecture can be modified by the user.

![](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/src/Semi_automatic_seg.png) 

<div align="center"> Semi-automatic segmentation module. Pipeline followed to segment microscopy images, the first part corresponds to the generation of the training and testing data set. The IPython notebooks gather the image sequences of a microscopy volume an takes it as input. With the image sequence the use should also provide the corresponding mask for the CNN training. Once the dataset is trained, it is used in the inference to predict the desired segmentations in all the volume. </div> <br />

 
All morphometric functionalities of CellWalker are accessible through this single window. Each tab in this panel is named accordingly. For example, the tab named Skeletonize contains all the functions related to skeletonization of 3D objects, such as- building, saving and opening skeletons, measurements on the skeletons etc.<br />

## Segmentation Google Colab tools
<div align="center"></p>
<table>
    <thead>
        <tr>
            <th align="center">Tool</th>
            <th align="center">Task</th>
            <th align="center">Link to example dataset</th>
            <th align="center">Link to the notebook in Colab</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center">Segmentation using CNN</td>
            <td align="center">2D/3D Segmentation</td>
            <td align="center">here</td>
            <td>  
                 <a href="https://colab.research.google.com/drive/1TIEr653j_EXpXCEEz1IettoDfkUkxU9D?usp=sharing"> 
                      <div align="center"> Open in Colab 
                      </div> 
                 </a> 
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td align="center">Conventional Segmentation</td>
            <td align="center">2D/3D Segmentation</td>
            <td align="center">here</td>
            <td>  
                 <a href="https://colab.research.google.com/drive/1TIEr653j_EXpXCEEz1IettoDfkUkxU9D?usp=sharing"> 
                      <div align="center"> Open in Colab 
                      </div> 
                 </a> 
            </td>
        </tr>
    </tbody>
</table>
<p></div>

## Classification Google Colab tools
<div align="center"></p>
<table>
    <thead>
        <tr>
            <th align="center">Tool</th>
            <th align="center">Task</th>
            <th align="center">Link to example dataset</th>
            <th align="center">Link to the notebook in Colab</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center">Classification using CNN</td>
            <td align="center">Image Classification</td>
            <td align="center">here</td>
            <td>  
                 <a href="https://colab.research.google.com/drive/1TIEr653j_EXpXCEEz1IettoDfkUkxU9D?usp=sharing"> 
                      <div align="center"> Open in Colab 
                      </div> 
                 </a> 
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td align="center">Conventional Classification</td>
            <td align="center">Image Classification</td>
            <td align="center">here</td>
            <td>  
                 <a href="https://colab.research.google.com/drive/1TIEr653j_EXpXCEEz1IettoDfkUkxU9D?usp=sharing"> 
                      <div align="center"> Open in Colab 
                      </div> 
                 </a> 
            </td>
        </tr>
    </tbody>
</table>
<p></div>
