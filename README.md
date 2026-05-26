# Task 2: Iris Dataset Exploratory Data Analysis & Visualization

This repository contains my submission for **Task 2** of the Synent Technologies Data Science Internship Program.

## 📌 Problem Statement
Analyzing raw dimensions of biological species is a classic classification challenge. In exploratory data science, visualizing physical features using multi-dimensional visual graphs is critical to isolate clustering behaviors, examine cross-correlations, and identify distinct classification boundaries.

The objective of this project is to construct standard, publication-grade graphs—histograms, scatter plots, bar charts, heatmaps, pairplots, and boxplots—to characterize the biological dimensions of Iris flowers and identify features that allow the accurate classification of distinct species.

---

## 📊 Dataset Details
* **Dataset Name**: Iris Species Dataset
* **Source**: [Kaggle Iris Dataset](https://www.kaggle.com/datasets/uciml/iris)
* **Dataset Shape**: 150 rows, 6 columns
* **Class Balance**: 50 Setosa, 50 Versicolor, 50 Virginica (perfectly balanced)
* **Features**: SepalLengthCm, SepalWidthCm, PetalLengthCm, PetalWidthCm

---

## 🛠️ Approach
Our exploratory data visualization pipeline utilizes Matplotlib and Seaborn to construct six distinct visual charts:
1. **Stacked Feature Histogram**: Displays measurement distributions by species, highlighting overlaps.
2. **Sepal & Petal Scatter Plot**: 2D interactions highlighting class clusters and linear boundaries.
3. **Average Dimensions Bar Chart**: Aggregates and compares average dimensions by species side-by-side.
4. **Traits Pearson Heatmap**: Calculates correlation coefficients between physical traits.
5. **Pairplot Matrix Grid**: Consolidated scatter grid of all feature pairs and individual KDE spreads.
6. **Feature Spread Boxplot**: Examines spreads, medians, quartiles, and outliers.

---

## 📈 Results
* **Separability Discovery**: Petal dimensions (`PetalLengthCm`, `PetalWidthCm`) are exceptional classifiers. `Iris-setosa` is completely linearly separable from the other two species due to its small petal size.
* **Correlation Insights**: Petal dimensions hold a powerful positive correlation (~0.963) with Sepal Length. In contrast, Sepal Width is negatively correlated with all other traits.
* **Saved Visualizations**:
  * Feature Histograms: `images/01_species_histogram.png`
  * Sepal vs. Petal Scatter: `images/02_sepal_petal_scatter.png`
  * Aggregated Averages: `images/03_species_bar.png`
  * Correlation Heatmap: `images/04_feature_heatmap.png`
  * Complete Pairplot Grid: `images/05_species_pairplot.png`
  * Feature Spread Boxplots: `images/06_feature_boxplot.png`

---

## 🎥 Video Walkthrough
A complete video demonstration of the project structure, code walkthrough, and analytical results in Visual Studio Code is embedded directly below. You can **watch and play it directly on GitHub**!

<video src="task2_walkthrough.mp4" width="100%" controls poster="images/05_species_pairplot.png">
  Your browser does not support the video tag. You can also <a href="task2_walkthrough.mp4?raw=true">download the video file directly</a> to watch it.
</video>

## 💻 Tech Stack
* **Language**: Python
* **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
