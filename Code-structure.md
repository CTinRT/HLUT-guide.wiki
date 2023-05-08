The code has been implemented both in Python (version 3.9.16) and Matlab (version 2021a). Both codes perform the same steps; potential minimal residual differences result from different rounding behavior in Python and Matlab.

# Python code
The python code consists of a main file (_main.py_), which loads resources from:
* _calculations.py_, a module containing the HLUT creation algorithms 
* _evaluations.py_, a module containing the evaluation algorithms and
* _report.py_, a module for the creation of a pdf report containing all results 

The results are saved in a subfolder Results/ which contains:
* .txt files containing the HLUTs for the head and body phantom setup as well as the HLUT for the averaged CT numbers (named e.g. HLUT_head.txt). The file contains a header; 4 spaces are used as separators.
* .csv files containing the HLUT without a header and with a comma as separator, as required by RayStation for direct import of the HLUT. 
* .pdf files containing the respective plots of the HLUTs.
* Plots and .txt files of the individual evaluation steps (named “Eval_step1_” etc.) saved in the subfolder “for_report”.
* A pdf report containing the HLUTs and the results of all evaluation steps, named "HLUT_evaluation_[date].pdf".

## Required Python packages
The necessary python packages to run the script are saved in _HLUT_calibration.yaml_:

| Package | Tested with version | Installation via|
| ------------- | ------------- | ------------- |
| [Numpy](https://numpy.org/) | 1.23.5 | conda or pip |
|[Matplotlib](https://matplotlib.org/)|3.7.1| conda or pip |
|[Scipy](https://scipy.org/)|1.10.1| conda or pip |
|[Scikit-learn](https://scikit-learn.org/)|1.2.2| conda or pip |
|[pandas](https://pandas.pydata.org/)|1.5.3| conda or pip |
|[reportlab](https://docs.reportlab.com/)|3.6.12| conda or pip | 
|[svg2rlg](https://pypi.org/project/svg2rlg/)|1.5.1| pip |
|[logger](https://pypi.org/project/logger/)|1.4| pip |
|[Openpyxl](https://openpyxl.readthedocs.io/en/stable/)|3.0.10| conda or pip |


# Matlab Code
The Matlab code consists of a main file (_main.m_) and a number of functions saved in the folder “Extra_files” for HLUT creation and evaluation. Results are saved in a subfolder Results/ which contains results similar to the ones described above for the python code, in summary:

* .txt and .csv files containing the three HLUTs (named e.g. HLUT_Head.txt).
* .png files containing the respective plots of the HLUTs, as well as for the individual evaluation steps. 
* A pdf report containing the HLUTs and the results of all evaluation steps.

## Required Matlab packages
The required Matlab packages include: 
* Optimization Toolbox (optimization_toolbox)
* Statistics and Machine Learning Toolbox (statistics_toolbox)
* MATLAB Report Generator (matlab_report_gen)

The toolbox matlab_report_gen is for the PDF generation of the evaluation report and can be left out, the HLUT generation and evaluation will still be performed, while optimization_toolbox and statistics_toolbox are needed for the HLUT generation.
To install extra packages in Matlab the following steps can be taken:
In the “Home” tab, click on “Add-Ons” and choose “Get Add-Ons” to get to the “Add-On Explorer”. In the search bar on the top right you can search for add-ons. Type here the name of the three above-mentioned toolboxes to see if they are included in your license and install them if they are.

![grafik](https://user-images.githubusercontent.com/118700879/234152510-4af27111-b291-4e1b-b965-1cba1a3127e9.png)

