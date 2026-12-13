# Air Quality Analysis using K-Means Clustering

## About the Project

This project explores air quality data using K-Means, an unsupervised machine learning algorithm. The aim is to identify patterns in environmental data by grouping observations with similar characteristics.

For this implementation, I selected PM2.5 and Temperature to group similar observations and visualize the clusters formed by the algorithm.

## Dataset Information

The dataset consists of 5,000 records and 10 features related to environmental conditions and air quality.

Some of the features include:
- Temperature and Humidity
- PM2.5 and PM10
- NO2, SO2 and CO
- Proximity to Industrial Areas
- Population Density
- Air Quality

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Implementation

The project was carried out in the following stages:

- **Data Exploration:** Loaded the CSV file and checked the columns, data types and missing values.
- **Feature Selection:** Selected PM2.5 and Temperature for the clustering analysis.
- **Data Visualization:** Created a scatter plot to understand the distribution of the selected features.
- **Feature Scaling:** Used MinMaxScaler to bring both features into a common range.
- **Choosing the Number of Clusters:** Applied the Elbow Method and compared SSE values for K ranging from 1 to 10.
- **K-Means Clustering:** Implemented the algorithm with 3 clusters using Scikit-learn.
- **Cluster Analysis:** Visualized the clusters and their centroids and compared the average feature values of each cluster.

## Results and Observations

The final model grouped the observations into three clusters.

| Cluster | Average PM2.5 | Average Temperature |
|---|---:|---:|
| 0 | 20.66 | 31.80 |
| 1 | 41.01 | 41.32 |
| 2 | 11.98 | 24.29 |

The clusters show different patterns in the selected features:

- **Cluster 0:** Contains observations with moderate PM2.5 and Temperature values.
- **Cluster 1:** Contains observations with the highest average PM2.5 and Temperature values.
- **Cluster 2:** Contains observations with the lowest average values.

These results show how K-Means groups observations based on similarities in the selected environmental features.

## Project Visualizations

### 1. Initial Data Distribution

The scatter plot shows the distribution of PM2.5 and Temperature before clustering.

![PM2.5 vs Temperature](images/initial_scatter_plot.png)

### 2. Elbow Method

The Elbow Method graph compares SSE values for different numbers of clusters. Based on the curve, K = 3 was selected.

![Elbow Method](images/elbow_method.png)

### 3. K-Means Clustering

The final visualization shows the three clusters formed by K-Means, along with their centroids.

![K-Means Clustering](images/kmeans_clusters.png)

## Project Structure

```text
air-quality-kmeans-clustering/
│
├── data/
│   └── updated_pollution_dataset.csv
│
├── notebooks/
│   └── air_quality_clustering.ipynb
│
├── images/
│   ├── initial_scatter_plot.png
│   ├── elbow_method.png
│   └── kmeans_clusters.png
│
└── README.md
```

## Running the Project

To run this project locally:

1. Clone the repository:

```bash
git clone https://github.com/saivenkatreddy30/air-quality-kmeans-clustering.git
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open the notebook inside the `notebooks` folder using Jupyter Notebook or VS Code.

4. Run the cells sequentially to reproduce the analysis and visualizations.
