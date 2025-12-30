
This repository contains one dataset named WC (Wearable Computing: Classification of Body Postures and Movements, PUC Rio) 
The dataset is provided to support reproducibility of the reported results.
We have provided  complete Python implementation of the proposed HAR pipeline. All scripts are organized according to the workflow.
The code is organized according to the logical stages of the framework and supports full reproducibility of the reported experiments.
Separate Google Colab Notebook files are provided for each dataset:
RealDisp_codefile.ipynb – Implementation and evaluation on the REALdisp dataset
Harth_codefile.ipynb – Implementation and evaluation on the HARTH dataset
WC_codefile.ipynb – Implementation and evaluation on the WC dataset
Each notebook independently executes the full workflow: data loading → preprocessing → segmentation → feature extraction → optimization → classification → evaluation.
Modules and Functions in each notebook:
1.Quaternion Wavelet Filtering
       to_quaternion() – Converts 3D sensor vectors into quaternions.
       wavelet_filter() – Applies wavelet thresholding to signals.
       filter_quaternion() – Filters quaternion signals channel-wise.
2.Sliding Window Segmentation
       sliding_hamming_window() – Segments the signal into overlapping windows with Hamming weighting.
3.Feature Extraction
       extract_features_from_window() – Computes statistical measures (std, skew, kurtosis) and spectral features (Welch PSD, spectral flux, roll-off, Shannon entropy, TEO).
4.Feature Optimization
       Genetic algorithm with fuzzy evaluation to adaptively select discriminative features.
5.Classification
       Hidden Markov Model with Gaussian emissions.
6.Utility Functions
       Data loading, preprocessing, saving results, and optional progress visualization with tqdm.
