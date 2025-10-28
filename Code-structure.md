The code has been tested both in Python (version 3.13) and Matlab (version 2023b). Both codes perform the same steps; potential minimal residual differences result from different rounding behavior in Python and Matlab.

# Code
The codes consist of a main file (main.py or main.m) where all the input parameters are to be stated. The input parameters are: 
* input_folder_name: The folder where the Excel file, with the measured CT numbers, is stored.
* file_name: The name of the Excel file.
* output_parameter: Can either be ‘MD’, ‘RED’, or ‘SPR’, where MD and RED can be used for photon therapy, while SPR can be used for particle therapy. 
* recon_type: Can either be ‘regular’ or ‘DD’, where ‘regular’ indicates regular CT reconstruction, while ‘DD’ indicates that the input is Siemens Healthineers DirectDensity CT images.
* output_folder_name: The folder where the output from the script should be stored. A subfolder will be created within this folder.
* e_prot: Initial energy of the particle beam – this parameter is ignored in case ‘output_parameter’ is MD or RED, but e_prot should be stated anyway for smooth execution of the code.

The code accepts multiple inputs for each parameter, however, the number of input values for each parameter should match, such that either a) one value for all parameters, b) the same number (>1) of values for all parameters, or c) one value for some parameters and the same number (>1) of values for the remaining parameters.
 
The code provided on GitHub comes with example values for all parameters.
The Python code can also run as command line tool by providing the input parameters as arguments.

If more than one value is given for some/all parameters, the code will loop over the parameter values, and it will make individual output subfolders for each run of the code.

The folder ‘utils’ contains additional scripts called by the main script. These include scripts to generate and evaluate a Hounsfield look-up table based on the CT numbers provided by the user in the Excel file.

The output includes:
* Three .txt files containing the HLUTs for the head and body phantom setup as well as the HLUT for the averaged CT numbers (named e.g. HLUT_head.txt). The file contains a header.
* Three .csv files containing the HLUT without a header and with a comma as separator, as required by RayStation for direct import of the HLUT.
* Figures of the generated HLUTs and of the evaluations.
* A PDF report containing the HLUTs and the results of all evaluation steps.

## Required Python packages
After setting up [Python](https://www.python.org/downloads/release/python-3139/) on the computer, the necessary python packages to run the script can be found in Python/utils/requirements.txt. To install the packages within the python environment, you can run pip install -r requirements.txt out of the folder of the requirements.txt in a command prompt.

## Required Matlab packages
The required Matlab packages include: 
* Optimization Toolbox (optimization_toolbox)
* Statistics and Machine Learning Toolbox (statistics_toolbox)
* MATLAB Report Generator (matlab_report_gen)

The toolbox matlab_report_gen is for the PDF generation of the evaluation report and can be left out, the HLUT generation and evaluation will still be performed, while optimization_toolbox and statistics_toolbox are needed for the HLUT generation.
To install extra packages in Matlab the following steps can be taken:
In the “Home” tab, click on “Add-Ons” and choose “Get Add-Ons” to get to the “Add-On Explorer”. In the search bar on the top right you can search for add-ons. Type here the name of the three above-mentioned toolboxes to see if they are included in your license and install them if they are.

![grafik](https://user-images.githubusercontent.com/118700879/234152510-4af27111-b291-4e1b-b965-1cba1a3127e9.png)

