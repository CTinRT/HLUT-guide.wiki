# Excel Sheet overview
The center-specific phantom CT data is imported via the prepared excel files. The exemplary Excel files, each contain five sheets:

* README: Which explains in detail how to adjust the Excel file for the user-specific data. Please read this before adjusting the data in the other sheets.
* CTnumbers: The measured CT numbers for the used tissue-equivalent phantom inserts, scanned in the head and body geometry as well as for additional evaluation measurements. Fields that need to be filled by the user are highlighted in orange.
* PhantomInserts: Elemental composition data for the used tissue-equivalent phantom inserts. The needed user input is the batch-specific mass density and, if relevant (not mandatory), the measured stopping-power ratio (SPR) for the inserts. Please note the inserts should be listed in the same order as in the sheet ‘CTnumbers’.
* TabulatedHumanTissues: The material parameters for the tabulated human tissues of a subset of the tissues described by Woodard and White (1986). DOI: https://doi.org/10.1259/0007-1285-59-708-1209. Here no user input is needed.
* ElementParameters: The atomic number (Z_i), mass number (A_i) and mean excitation energy (I_i) of the relevant elements. Here, typically, no user input is needed.

It is advised to fill the measured CT numbers into ‘Blank’ Excel files created for each tested phantom (“BLANK_DataForCTCalibration_GammexAEDphantom.xlsx”, “BLANK_DataForCTCalibration_EPTNphantom.xlsx”, or “BLANK_DataForCTCalibration_QRMphantom.xlsx).

# Data input
The necessary input from the user is the measured CT numbers in the sheet “CTnumbers” and, if relevant, the measured SPRs in the sheet “Phantominserts”. The respective columns are shaded bright orange. Furthermore, the user needs to double-check that the mass density and the elemental composition of the phantom inserts in “PhantomInserts” match the specific phantom used. Changes between different phantom production batches can occur and could lead to deviations! The respective columns are shaded in grey. Also note, the scripts expect the data for the phantom inserts to come in the same order, so if changes are made to the order or number of inserts included in either the sheet “CTnumbers” or the sheet “Phantominserts”, the other sheet should be changed consistently.