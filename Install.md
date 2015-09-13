# Installation

Below are instructions for the two installation types available for ECG Viewer. Type 1 describes how to install ECG Viewer for use without MATLAB. Type 2 describes how to install/setup ECG Viewer if you have MATLAB installed. If you don’t know what MATLAB is…then Type 1 is for you.

## Type 1: Standalone Application

**Software Dependencies:** Software needed to run ECG Viewer 

- MATLAB Compiler Runtime (MCR) vxx or higher -OR- MATLAB v20xx or higher

*[Note] Older versions probably work as long as it’s not too old. If you have MATLAB installed you likely already have the MCR installed.*

### How to Install

1. If you don't have the full MATLAB software package installed you will need to install the MATLAB Compiler Runtime (MCR) to let ECG Viewer work. Download and run MCRInstaller.exe [here](http://). 

2. Before using the database features the first time you must create a datasourse in your Windows environment named "ann_db". For details see [http://matlab.izmiran.ru/help/toolbox/database/instal12.html#18933]([http://matlab.izmiran.ru/help/toolbox/database/instal12.html#18933](http://matlab.izmiran.ru/help/toolbox/database/instal12.html#18933)). This is only done once. This datasource must point to your Access database file. Please use the annotations.mdb file supplied as a blank database and rename it if needed.

3. Unzip the ECGViewer_install.zip package. Run ECG_Viewer.exe to open the ECG Viewer user interface.

## Type 2: MATLAB Source Code

Below are a list of dependencies that must be present and/or installed before using ECG Viewer.

**Software Dependencies:** Software needed to run ECG Viewer 

- MATLAB v20xx or higher - Older versions probably work as long as it’s not too old. If you don’t have MATLAB, please see Type 1 installation above.

**MATLAB Toolbox Dependencies:** Toolboxes needed to run certain aspects of ECG Viewer

- MATLAB Database Toolbox (OPTIONAL, needed IF you want to use the annotation features)
- MATLAB Wavelet Toolbox (OPTIONAL, needed IF using wavelet filtering)

### How to Install
1. Download or clone the ECG Viewer GitHub repository found here: [https://github.com/jramshur/ECG_Viewer](https://github.com/jramshur/ECG_Viewer)
2.  Run the *main.m* file within MATLAB command window to open the user interface.

----

### Page Todo
- update the standalone install section
- update links
- add link to download repository and the standalone .zip package