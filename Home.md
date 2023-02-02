## Dependencies
* Cellwalker was built on Blender 3.2.2 (It requires Blender ≥ 3)<br>
* Other dependencies can be installed using a python environment file provided as 'cellwalker-blender.yml'. Detailed information on the installation of python environment are given further in this document.

## Installation
Download the repository and identify the folder 'CellWalker'. Compress the folder to create a zip file - CellWalker.zip
Open Blender (recommended version ≥ 3).<br>
If you have a previous version of the CellWalker addon installed, then go to Edit>Preferences. Select Add-ons tab and search for 'CellWalker' in the list of available Add-ons. Click on the drop-down arrow to toggle the information of the addon. Click on Remove button in the information block. The Add-on will be removed. Then restart Blender to ensure the old modules are unloaded.<br><br>

To install CellWalker.zip file as Add-on, start Blender and go to Edit>Preferences. Select Add-ons tab and click on Install. Now identify the CellWalker.zip file and click on Install Add-on button. If there is no error, the addon will get loaded. Now identify the CellWalker addon in the list and click on the check-box against it to activate the addon. The CellWalker add-on should now be accessible in the Sidebar which can be opened by pressing 'N' on the keyboard.<br><br>

![](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/misc/installation.png) 

## Instructions to setup an Anaconda python environment so that the external python packages will work inside the blender addon.

Easiest way to create an Anaconda environment is using the .yml file provided in the repository. It sets the Python version to 3.10.6 which has been tested with Blender 3.3.1.<br>
Install Anaconda Python (https://www.anaconda.com/products/distribution) and open the Anaconda Prompt command line window (on Linux just open the terminal window).
Navigate to the folder where you downloaded the repository and use the following command to create the anaconda environment.

```
conda env create -f cellwalker-blender.yml
```

You can now go the 'envs' folder inside the Anaconda installation folder using a file browser. Here you will see a subfolder named 'cellwalker-blender'.
This is the folder which holds your environment which will be useful for the CellWalker-blender add-on for certain functionalities.<Br>

Please go to the end of this document to know how to tell CellWalker-blender add-on to use this Python environment.<br>

If you do not want to use the .yml file, then there is an option of creating the Anaconda environment yourself. This can be a lengthy process but it will give you more flexibility to install the packages and their versions that you want. Please read below to know how.<br>

Start the Blender software and go to script tab, see python version in the scripting window first line:<br>
Example line- PYTHON INTERACTIVE CONSOLE 3.10.2 (main, Jan 27 2022, 08:34:43) [MSC v.1928 64 bit (AMD64)]<br>

Create an Anaconda environment using the following command. Note that the python version specified here is 3.10 because the Blender's python version was 3.10.2.

```
conda create --name cellwalker-blender python=3.10
```

Accept to install required packages for this environment and the command will install the environment named cellwalker-blender inside your Anaconda installation.You can check the folder in which this environment is installed. Go to folder-<br>
<Your anaconda installation>\envs

Here you will see all the available environments. Each environment is in its own folder. When you install any other packages to a specific environment, they are installed inside the folder dedicated to that particular environment.<br>

Now, start the Anaconda prompt command line window and activate the environment.

```bash
conda activate cellwalker-blender
```
<br>
Once activated, you should see the name of the environment in brackets at the beginning of the line- (cellwalker-blender) C:\some_path><br>


Now you are inside the enviromnent 'cellwalker-blender'. This means, any package you will install or uninstall will happen inside the cellwalker-blender environment and it will not affect any other environments.<br>

On the command prompt run the following commands to install required modules.
```bash
pip install -r requirements.txt
```
<br>
On some systems (confirmed for Windows), the installation of the kimimaro package may give errors. This is because some dependencies need Microsoft Visual C++ 14.0 or greater. To resolve the issue download and install Microsoft C++ Build Tools from https://visualstudio.microsoft.com/visual-cpp-build-tools/Remember. Select Workloads and check the option of 'Desktop development using C++' during the installation. Then try installing kimimaro again using 'pip install kimimaro'.<br><br>

Once all the packages are installed, you have to define the path for your environment folder in the config.py file which is located inside the CellWalker folder. Usually, the path is- '<your_anaconda_path>/envs/cellwalker-blender/Lib/site-packages'. After updating the path in config.py file, compress the CellWalker folder again and reinstall it as Add-on as described before.<br>

Alternatively, it is also possible to type your environment path in the text box provided in the CellWalker add-on.




