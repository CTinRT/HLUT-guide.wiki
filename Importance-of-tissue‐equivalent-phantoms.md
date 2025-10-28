Using a phantom that is tissue-equivalent for protons is a key aspect of the consensus guide, as described in its first step. For the Hounsfield look-up table (HLUT) calibration, a hybrid approach is implemented. Phantom inserts are used for the stoichiometric CT number estimation of tabulated human tissues, but also directly considered in the HLUT fitting procedure. With the hybrid method, more datapoints can be included in the fit procedure, especially in the lung and bone region.  diminishes the influence of uncertainties in the phantom material composition as well as in the composition of the tabulated human tissue data. 

The hybrid approach is only admissible for phantoms tissue-equivalent for protons, where both the phantom inserts and the tabulated human tissue data are described by the same curve. For insufficiently tissue-equivalent phantoms, the two datasets will diverge, especially in the lung and bone regions. The importance of a tissue-equivalent phantom was stressed in the work of Gomà et al. [1] and is illustrated in the following by comparing HLUTs generated with a sufficient and a non-compliant phantom. All underlying data and the resulting HLUTs are available in the GitHub file 
[Phantom_comparison.xlsx](https://github.com/CTinRT/HLUT-guide/files/12562843/Phantom_comparison.xlsx).

## Phantom scans
CT scans of a tissue-equivalent guide-compliant phantom (Gammex Advanced Electron Density Phantom, Sun Nuclear) and a phantom insufficiently tissue-equivalent for protons (CIRS 062M, Sun Nuclear) were acquired with a SOMATOM Confidence CT scanner (Siemens Healthineers, Forchheim, Germany) at 120 kVp and reconstructed with a Qr40 kernel, SAFIRE level 3, and iterative beam hardening correction (iBHC) of bone. Following the consensus guide, the soft tissues were scanned separately, while the bone inserts were scanned one at a time, placed in the middle of the phantom. For both phantoms, the inner head geometry was used. Elemental composition and measured CT numbers are saved in the excel sheet PhantomInserts.

## CT number estimation
For each phantom separately, the measured CT numbers and the chemical compositions of the phantom inserts were used to calibrate two different CT number estimation methods, namely the approach of Scheider et al. [2] and the Karolinska method described in Ödén et al [3]. 
Each of the four resulting combinations were applied to the tabulated human tissues given by Woodard and White [4] as listed in the consensus guide. The resulting estimated CT numbers are listed in the sheet TabulatedHumanTissues.

## Influence of tissue-equivalency	
To investigate the influence of the tissue equivalency, different HLUT specification approaches were applied: 1) The hybrid approach described in the consensus guide including both the phantom inserts and the tabulated human tissues in the linear regression, 2) only the tabulated human tissues in the linear regression (in literature often described as the stoichiometric approach), and 3) including only the phantom inserts in linear interpolation. For both 1) and 2), the piecewise linear curve was defined applying the strategy for the placement of the connection points described in the consensus guide. As in the consensus guide, connection point number 10 at 2000 HU is only stated to illustrate the slope of the HLUT in the bone region and is not an actual connection point. Also note that for the phantom-inserts-only HLUTs, the number of connection points differ, as there are different numbers of phantom inserts for the two phantoms, and each insert corresponds to one connection point. The resulting HLUTs are given by their connection points in the sheet HLUTs.

## Resulting HLUT accuracy	
The resulting HLUTs are displayed in Figure 1. The HLUTs based on the tissue-equivalent guide-compliant phantom all lie closely together, whereas the HLUTs based on the insufficiently tissue-equivalent phantom diverge in the bone region. There, the choice of the stoichiometric estimation method introduces stopping-power ratio (SPR) prediction differences of more than 2%, with all curves showing differences to those obtained with the tissue-equivalent phantom. This illustrates the general limitation when using a stoichiometric calibration without a sufficiently tissue equivalent phantom for HLUT calibration. 
Three additional datapoints are included in the plot to evaluate the accuracy of the resulting HLUT: An additional tissue-equivalent cortical bone insert, diameter 30 mm, based on the CIRS EPTN phantom, was scanned with the same CT settings as for the two phantoms above on a Siemens SOMATOM Drive scanner. CT number consistency to the SOMATOM Confidence CT the scanner models was verified during clinical quality assurance. This phantom insert is included in the sheet PhantomInserts.  
Furthermore, two datapoints for biological bone materials were taken from literature (Taasti et al., Phys Med Biol (2018), and Möhler et al. Phys Med Biol (2018)). These two biological bone materials were scanned with a Siemens SOMATOM AS and Flash CT scanner, respectively, which are equivalent to the Confidence and Drive scanner used in this investigation. Both biological bone materials were scanned at 120 kVp with similar reconstruction settings as used here. The SPR of the biological bone materials were experimentally measured. The measured (CT number in HU, SPR) for the biological bone materials were (1607.6 HU, 1.737) and (1559.4 HU, 1.7224). 
All three datapoints are well-described by the HLUT curves generated with the tissue-equivalent phantom.

![grafik](https://github.com/CTinRT/HLUT-guide/assets/118700879/6ad536cf-a01c-4eb1-9d6f-fecbfe30423a)

Figure 1: Influence of the phantom and calibration method choice on the generated Hounsfield look-up table (HLUT).


### References 
[1]	Gomà C, Almeida IP, Verhaegen F. Revisiting the single-energy CT calibration for proton therapy treatment planning: A critical look at the stoichiometric method. Phys Med Biol 2018;63:235011. https://doi.org/10.1088/1361-6560/aaede5.

[2]	Schneider U, Pedroni E, Lomax A. The calibration of CT Hounsfield units for radiotherapy treatment planning. Phys Med Biol 1996;41:111–24. https://doi.org/10.1088/0031-9155/41/1/009.

[3]	Ödén J, Zimmerman J, Poludniowski G. Comparison of CT-number parameterization models for stoichiometric CT calibration in proton therapy. Phys Medica 2018;47:42–9. https://doi.org/10.1016/j.ejmp.2018.02.016.

[4]	Woodard HQ, White DR. The composition of body tissues. Br J Radiol 1986;59:1209–18. https://doi.org/10.1259/0007-1285-59-708-1209.

