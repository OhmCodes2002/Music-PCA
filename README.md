# Music PCA: Revealing the Hidden Structure of Genres

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Data Science](https://img.shields.io/badge/Data%20Science-PCA-orange)
![LinkedIn Ready](https://img.shields.io/badge/LinkedIn-Ready-success)

## Overview
This project applies **Principal Component Analysis (PCA)** to a high-dimensional music dataset to uncover mathematical structure within human-defined genres. Using the **Free Music Archive (FMA)** dataset, we compress over 500 audio features (MFCCs, spectral centroids, chroma, etc.) into visualizable dimensions.

**Question:** Can algorithms naturally separate Classical music from Electronic, purely based on acoustic math? 

**Answer:** Yes! Check out the visual results in the notebook.

## Key Insights
1. **High Dimensionality is Compressible:** Music audio features are highly correlated. We can reduce our dataset from 518 features down to ~60 features and still retain **90% of the variance**.
2. **Genre Clustering:** In a 2D PCA projection, genres like Classical and Electronic occupy completely opposite sides of the spectrum.
3. **Feature Loadings:** The primary axis (PC1) is heavily driven by **energy and spectral brightness** (separating loud/bright tracks from quiet/dark tracks).

## Project Structure
- `music_pca_analysis.ipynb`: The main Jupyter Notebook with end-to-end data loading, scaling, modeling, and Plotly/Seaborn visualizations.
- `requirements.txt`: Python dependencies.

## How to Run Locally
1. Clone this repository.
2. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
3. Run Jupyter Notebook:
   ```bash
   jupyter notebook music_pca_analysis.ipynb
   ```
*(Note: The notebook will automatically download the FMA metadata files (~30MB) upon the first run).*

## Tools Used
* **Pandas & NumPy:** Data wrangling and complex multi-index parsing.
* **Scikit-Learn:** `StandardScaler` for normalization and `PCA` for dimensionality reduction.
* **Seaborn & Matplotlib:** Static plots (Scree plot, 2D Scatter, Loadings).
* **Plotly:** Interactive 3D PCA visualization.

---
*Created as a data analytics portfolio project. Feel free to connect with me on LinkedIn!*
