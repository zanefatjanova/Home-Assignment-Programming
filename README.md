# fMRI Analysis of Epilepsy Using Neurosynth

**Author: ** Zane Fatjanova
**Date Completed: ** December 17th, 2026
**Course: ** Programming for Psychologists
**Neurosynth concept: ** https://neurosynth.org/analyses/terms/epilepsy/

## Project description
This project visualises the Neurosynth meta-analysis map for the term "epilepsy". The functional z-score map is overlaid on an anatomical brain scan with Nilearn to show which brain regions are typically associated with epilepsy. The positive z-values are then extracted with NiBabel and shown in a histogram to illustrate their distribution.

## Table of contents
- ZF_Home_Assignment.ipynb: the main notebook with all code and documentation
- anatomical.nii: anatomical MRI template used as background
- epilepsy_uniformity-test_z_FDR_0.01.nii: neurosynth z-score statistical map for epilepsy
- brain_map.png: statistical map overlaid on the anatomical image
- histog.png: histogram of the positive z-values in the map
- pull_request_ZF.png: screenshot of pull request
- PR_Files_Changed.png: screenshot of feedback given to another student

## Python packages used
- os: finding working folder and building paths
- glob: finding the .nii data files
- nibabel: loading the MRI file and getting voxel data
- nilearn: plotting the statistical map on the anatomical scan
- matplotlib: creating and saving the histogram

## How to run:
1. Create and activate a conda environment
2. Install the packages: conda install -c conda-forge nibabel nilearn matplotlib
3. Put the notebook and both .nii files in the same folder
4. Open ZF_Home_Assignment.ipynb in VS Code, select the kernel and click Run All
