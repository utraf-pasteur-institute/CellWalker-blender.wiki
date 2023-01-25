## Dependencies
* Cellwalker was built on Blender 3.2.2 (It requires Blender ≥ 3)<br>
* Other dependencies can be installed using a python environment file provided as 'cellwalker-blender.yml'. For detailed information on the python environment installation, please refer to the README.txt file inside CellWalker folder.

## Installation
Quick instructions-<br>
Download the repository and identify the folder 'CellWalker'. Compress the folder to create a zip file - CellWalker.zip
Open Blender (recommended version ≥ 3).<br>
If you have a previous version of the CellWalker addon installed, then go to Edit>Preferences. Select Add-ons tab and search for 'CellWalker' in the list of available Add-ons. Click on the drop-down arrow to toggle the information of the addon. Click on Remove button in the information block. The Add-on will be removed. Then restart Blender to ensure the old modules are unloaded.<br><br>

To install CellWalker.zip file as Add-on, start Blender and go to Edit>Preferences. Select Add-ons tab and click on Install. Now identify the CellWalker.zip file and click on Install Add-on button. If there is no error, the addon will get loaded. Now identify the CellWalker addon in the list and click on the check-box against it to activate the addon. The CellWalker add-on should now be accessible in the Sidebar which can be opened by pressing 'N' on the keyboard.<br><br>

Instructions to setup an Anaconda python environment so that the external python packages will work inside the blender addon.

Start the Blender software and go to script tab, see python version in the scripting window first line:Example line- PYTHON INTERACTIVE CONSOLE 3.10.2 (main, Jan 27 2022, 08:34:43) [MSC v.1928 64 bit (AMD64)]

Create an Anaconda environment using the following command. Note that the python version specified here is 3.10 because the Blender's python version was 3.10.2.conda create --name cellwalker-blender python=3.10

Accept to install required packages for this environment and the command will install the environment named cellwalker-blender inside your Anaconda installation.You can check the folder in which this environment is installed. Go to folder-
<Your anaconda installation>\envs

Here you will see all the available environments. Each environment is in its own folder. When you install any other packages to a specific environment, they are installed inside the folder dedicated to that particular environment.

Now, start the Anaconda prompt command line window and activate the environment.

```bash
conda activate cellwalker-blender
```

Once activated, you should see the name of the environment in brackets at the beginning of the line- **(cellwalker-blender) C:\Users\harsh>**<br>
See the image below.<br>


Now you are inside the enviromnent 'cellwalker-blender'. This means, any package you will install or uninstall will happen inside the cellwalker-blender environment and it will not affect any other environments.<br>

On the command prompt run the following commands to install required modules.
```bash
pip install -r requirements.txt
```

On some systems (confirmed for Windows), the installation of the kimimaro package may give errors. This is because some dependencies need Microsoft Visual C++ 14.0 or greater. To resolve the issue download and install Microsoft C++ Build Tools from https://visualstudio.microsoft.com/visual-cpp-build-tools/Remember. Select Workloads and check the option of 'Desktop development using C++' during the installation. Then try installing kimimaro again using ```pip install kimimaro```.<br>

Once all the packages are installed, you have to define the path for your environment folder in the python_environment.txt file which is located 

![](https://github.com/utraf-pasteur-institute/Cellwalker-blender/blob/main/misc/installation.png) 



