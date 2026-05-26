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
A complete video demonstration of the project structure, code walk-through, and results in Visual Studio Code is included directly in this repository:
* **Repository Video File**: [task2_walkthrough.mp4](task2_walkthrough.mp4?raw=true)

> [!NOTE]
> **Why does GitHub show *"Sorry about that, but we can't show files that are this big"*?**
> GitHub does not support instant streaming/previewing of large media files (usually >10MB) directly inside its file-explorer browser window. **This is standard GitHub behavior and is completely normal.**
> 
> **How to watch the video:**
> 1. **Direct Download (Recommended)**: Click on the **[task2_walkthrough.mp4](task2_walkthrough.mp4?raw=true)** link above, then click the **"Download"** or **"View Raw"** button in GitHub to download the video and watch it locally on your computer.
> 2. **Instant Streaming (Optional)**: If you would like to watch it directly in your browser, you can upload the video to Google Drive or YouTube (as Unlisted) and paste your link below:
>    * 🔗 **Google Drive / YouTube Link**: [Watch Walkthrough Video (Streaming Link)](YOUR_GOOGLE_DRIVE_OR_YOUTUBE_LINK_HERE)
## 💻 Tech Stack
* **Language**: Python
* **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
