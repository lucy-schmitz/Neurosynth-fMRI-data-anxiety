**Project Title:** Plotting Neurosynth meta-analysis fMRI data about anxiety
<br>
**Name:** Lucy Schmitz
<br>
**Date notebook completed:** 04.12.2026
<br>
**Link to Neurosynth page:** https://neurosynth.org/analyses/terms/anxiety/

**Table of contents:**
<br>
Data used: 
<br>
  Anatomical data: anatomical.nii 
<br>
  Functional data: anxiety_uniformity-test_z_FDR_0.01.nii
<br>
Notebook with the code: Assignment.ipynb

**Plotting Neurosynth meta-analysis fMRI data about anxiety**

This project visualises Neurosynth meta-analysis fMRI data for the term "anxiety" and plots the distribution of its z-scores. It is written in Python and runs in a Jupyter notebook.

**Data:**
- Downloaded here: https://neurosynth.org/analyses/terms/anxiety/
- Functional data: the uniformity test map for the term "anxiety".
- Anatomical data: a higher-resolution MRI scan of the human brain, used as the background image.

**What the code does:**
- Finds the files in a folder with pathmanager Os and Glob.
- Plots the statistical map on the anatomical scan with nilearn.plotting.plot_stat_map.
- Loads the functional data with nibabel, keeps only positive values (data > 0) and plots a histogram of the z-scores with matplotlib.

**Interpreting the figures:**
- The plot of the statistical map on the the anatomical scan shows which brain regions are typically associated with anxiety.
- The histogram of the z-scores from the functional data shows how many voxels have a given z-score. A high z-score means that studies using the term "anxiety" consistently report activation at that voxel representing a location in the brain (voxel = 3D pixel, a small cube of brain tissue). It expected that fewer voxels have very high z-scores, because only a few brain regions are reported consistently across studies on anxiety.

**Setup:**
<br>
Language: Python 3.12.4
<br>
Packages: os, glob, matplotlib, nilearn, nibabel

Virtual environment manager: conda
<br>
Create a new environmnent:
<br>
conda create --name [add a name for your environment] python=3.12.4
<br>
conda activate [the name of your environment]
<br>
pip install matplotlib nilearn nibabel

In VS Code, select the new environment as the kernel for the notebook.

**How to run:**
<br>
Download the data from https://neurosynth.org/analyses/terms/anxiety/
<br>
Open the notebook, make sure to check your file paths, and then run all cells. This creates the brain plot and the histogram.
