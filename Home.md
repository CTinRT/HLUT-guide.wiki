# Welcome to the HLUT generation guide Wiki!
This code repository contains a Python and Matlab script to perform the steps described in the consensus guide for generation and evaluation of Hounsfield look-up tables (HLUTs) as presented in the publication ‘Consensus guide on CT-based prediction of stopping-power ratio using a Hounsfield look-up table for proton therapy’, DOI: [10.1016/j.radonc.2023.109675](https://www.sciencedirect.com/science/article/abs/pii/S016781402300213X). The code repository has been updated to also support setting up HLUTs for mass density (MD) and relative electron density (RED).

The repository includes:
* Excel files with exemplary CT number measurements of different tissue-equivalent calibration phantoms scanned at different CT scanners. Blank Excel files which can be adapted to match the CT scans performed by the user are also provided for each tested tissue-equivalent phantom for easy input.
* A Python code for generating and evaluating HLUTs based on these CT measurements.
* A Matlab code for generating and evaluating HLUTs based on these CT measurements.

The Python and Matlab codes are equivalent and give the same results.

# Acknowledgements
The guide was initiated within the [ESTRO Physics Workshop 2021](https://www.estro.org/About/Newsroom/Newsletter/Physics/2021-Physics-Workshop-Science-in-Development-Physi) on Clinical translation of CT innovations in radiation oncology: opportunities, requirements and standardization. Contributors include the workshop participants as well as members of the [European Particle Therapy Network](https://www.estro.org/Science/EPTN) (EPTN) Work Package 5.

# Contribute
The guide represents a consensus found between the contributing participants. If you wish to contribute to this consensus, or if you have ideas to extend the code repository, please contact the main authors of the publication.

# Publish and cite
If you use the guide for your scientific work, please cite DOI: [10.1016/j.radonc.2023.109675](https://www.sciencedirect.com/science/article/abs/pii/S016781402300213X). Thank you for your support.

# Disclaimer
The authors do not take any responsibility for the application of the presented code. Any application of the created HLUT in a clinical context is the responsibility of the professionally accountable medical physicists and physicians. Please also read the README and LICENSE file included in the repository.
