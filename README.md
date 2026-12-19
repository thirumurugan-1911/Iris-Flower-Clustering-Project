# Iris Flower Clustering Project

A simple, beginner-friendly machine learning project that groups iris flowers into three clusters using **K-Means (k = 3)**. The notebook works with an Iris CSV file that **you upload yourself**. No dataset is built in, generated or downloaded.

## Project Overview

The notebook `Iris_Flower_Clustering_Project.ipynb` completes three tasks:

1. **Task 1:** Apply K-Means clustering with `k=3` on the flower measurements.
2. **Task 2:** Visualize the three predicted clusters in a scatter plot.
3. **Task 3:** Compare the predicted clusters with the true species labels (when the CSV contains them).

## Features

- Dataset upload for both **Google Colab** (`files.upload()`) and **local Jupyter Notebook** (file-path input)
- Automatic detection of the four measurement columns and the species column, with an option to select them manually
- Data preparation: missing values filled with the median, duplicates removed, features standardized with `StandardScaler`
- True species labels are never used to train the model
- Clear error messages for invalid uploads or missing columns
- Works with different compatible Iris CSV files

## Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Structure

```
.
├── Iris_Flower_Clustering_Project.ipynb
└── README.md
```

## Dataset Requirements

You must provide your own Iris dataset as a `.csv` file. It should contain:

- Four numerical measurement columns: Sepal Length, Sepal Width, Petal Length, Petal Width (exact names do not matter)
- Optionally, a Species / label column (needed only for Task 3)

If the file has no label column, the notebook still completes the clustering and the scatter plot, and explains that the true-label comparison cannot be done.

## How to Run

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and choose **File > Upload notebook**.
2. Select `Iris_Flower_Clustering_Project.ipynb`.
3. Run the cells from top to bottom.
4. When the upload cell runs, click **Choose Files** and select your Iris CSV.

### Option 2: Local Jupyter Notebook

1. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
   ```
2. Start Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open `Iris_Flower_Clustering_Project.ipynb` and run the cells from top to bottom.
4. When asked, type the path to your Iris CSV file (for example `C:\data\iris.csv` or `/home/user/iris.csv`).

## Notebook Workflow

1. Import libraries
2. Upload and load the dataset (filename, first five rows, shape, columns, data types, numerical and categorical columns)
3. Data preparation (missing values, duplicates, feature selection, standardization)
4. **Task 1:** K-Means with `k=3`, `random_state=42`, `n_init=10`, stored in the `Predicted_Cluster` column
5. **Task 2:** Scatter plot of the clusters (Petal Length vs Petal Width when available)
6. **Task 3:** Comparison of predicted clusters and true species using a DataFrame, a crosstab and a heatmap
7. Final output summary

## Understanding the Results

K-Means does not know the species names. It only groups flowers with similar measurements, and the cluster numbers are arbitrary. Cluster 0 does not automatically mean Setosa, Cluster 1 does not automatically mean Versicolor, and Cluster 2 does not automatically mean Virginica. The contingency table shows how each true species is spread across the predicted clusters.

On the standard Iris data, Setosa is usually separated cleanly, while Versicolor and Virginica overlap slightly.

## Author

Thirumurugan B

## License

This project is for educational purposes.
