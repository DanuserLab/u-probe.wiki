# Installation

## Installing MATLAB
We recommend using MATLAB 2021a or newer. You can download MATLAB from the [Mathworks](https://www.mathworks.com) website. If your institution does not have a license, you can temporarily use a trial version.

## Cloning Git Repository
- For Windows-based machines, install [Git for Windows](https://gitforwindows.org)
- Install [GitHub Desktop](https://desktop.github.com) (not available on Linux)
- Using GitHub Desktop, clone the DanuserLab Biosensor Repository with GitHub Desktop

Click Current Repository, Add, Clone Repository, and provide URL for DanuserLab Biosensor Repository (e.g., https://github.com/DanuserLab/Biosensor.git).  Select where you will save the data.  We recommend that you save it to to the default location for MATLAB, which is often within your Documents folder (e.g., ~/Documents/MATLAB).

<img width="902" alt="image" src="https://user-images.githubusercontent.com/42547789/218814833-e0935722-d557-41e7-a1b6-6ed61cd8b8ca.png">

## Adding Biosensor Repository to MATLAB Path.
MATLAB needs to know where to look for the Biosensor software. Thus, you will need to add the repository to the MATLAB path.  To do this, open the MATLAB software. In the command window, type the command (addpath(genpath("path/to/the/biosensor/repository")).  

