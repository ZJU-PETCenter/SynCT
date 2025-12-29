# SynCT
A plugin for registering PET to a standard template!

## Introduction
This plug-in comprises eight major functional modules, namely Dicom2Nifti, Rigid Register, Skull Strip, CTclip, Synthmorph Register, Dice Calculate, SUVr Mapping, and SUVr Calculate.
- Dicom2Nifti: This module is used to convert DICOM files into NIFTI format files.
- Rigid Register: This module is used for rigid registration.
- Skull Strip: This module is used for skull stripping.
- CTclip: This module is used to set the intensity values of CT images and determine whether to use normalization.
- Synthmorph Register: This module is used for nonlinear registration using Synthmorph.
- Dice Calculate: This module is used for calculating the Dice index.
- SUVr Mapping: This module is used to convert SUV values of PET images into SUVR values.
- SUVr Calculate: This module is used to obtain the SUVR value of a specified brain region.

## Environment Configuration
The SynCT plugin is utilized on the 3D Slicer platform
- Install Slicer 5.8.1 by following the [Installation guide](https://download.slicer.org)
- Download source code
```
git clone https://github.com/Hukangjun/SynCT.git
```
- Install Python dependencies according to requirements.txt
- Download the two synthmorph weight files from the [Synthmorph website](https://martinos.org/malte/synthmorph) and place them in the folder SynCT/mri_synthmorph/synthmorph 
```
synthmorph.affine.2.h5
synthmorph.deform.3.h5
```