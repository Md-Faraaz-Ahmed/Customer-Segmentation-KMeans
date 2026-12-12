# Customer Segmentation Using K-Means Clustering

## Project Overview

This project applies **K-Means Clustering**, an unsupervised machine learning algorithm, to segment mall customers based on their **Annual Income** and **Spending Score**.

Using a dataset of 200 customers, the project identifies five distinct customer segments through data exploration, feature standardization, clustering, and model evaluation.

The **Elbow Method** and **Silhouette Score** are used to support the selection of the number of clusters. The final model achieves a Silhouette Score of approximately **0.5547**.

The project also analyzes the age and gender distribution of each customer segment to provide additional demographic insights. These findings can help inform potential customer targeting and marketing strategies.

## Project Objectives

- Analyze customer data to understand patterns in annual income and spending behaviour.
- Perform Exploratory Data Analysis (EDA) to examine the dataset and assess data quality.
- Apply feature standardization using `StandardScaler` before clustering.
- Determine a suitable number of customer segments using the Elbow Method and Silhouette Score.
- Implement K-Means Clustering to identify five distinct customer segments.
- Visualize customer segments based on annual income and spending score.
- Analyze cluster characteristics using customer count, average age, annual income, and spending score.
- Examine the age and gender distribution across the identified customer segments.
- Derive meaningful customer insights that can support potential marketing and business decisions.

## Dataset Description

The project uses the **Mall Customers Dataset**, which contains customer demographic and spending information.

- **Total Records:** 200 customers
- **Total Features:** 5 columns
- **Data Format:** CSV

### Dataset Columns

| Column | Description |
|---|---|
| CustomerID | Unique identifier assigned to each customer. |
| Gender | Gender of the customer. |
| Age | Age of the customer in years. |
| Annual Income (k$) | Customer's annual income in thousands of dollars. |
| Spending Score (1-100) | Spending score assigned to the customer based on their purchasing behaviour. |

### Features Used for Clustering

The K-Means model uses the following two features:

- **Annual Income (k$)**
- **Spending Score (1-100)**

CustomerID is excluded because it is an identifier rather than a meaningful clustering feature. Age and Gender are retained for demographic analysis and customer profiling after clustering.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language used for data analysis and machine learning. |
| Google Colab | Cloud-based environment used to develop and execute the notebook. |
| Pandas | Data loading, manipulation, exploration, and analysis. |
| Matplotlib | Creating data visualizations and charts. |
| Seaborn | Statistical data visualization. |
| Scikit-learn | Feature standardization, K-Means clustering, and model evaluation. |

### Machine Learning Techniques

- **K-Means Clustering:** Unsupervised learning algorithm used to group customers.
- **StandardScaler:** Standardizes the selected clustering features.
- **Elbow Method:** Helps identify a suitable number of clusters.
- **Silhouette Score:** Evaluates cluster cohesion and separation.

## Project Workflow

The project follows these steps:

1. **Data Loading:** Import the Mall Customers dataset into Google Colab.
2. **Data Exploration:** Examine the dataset structure, summary statistics, missing values, and duplicate records.
3. **Feature Selection:** Select Annual Income and Spending Score as the clustering features.
4. **Feature Standardization:** Apply StandardScaler to bring the selected features onto a comparable scale.
5. **Optimal Cluster Selection:** Use the Elbow Method and Silhouette Score to evaluate different cluster counts.
6. **Model Building:** Train the K-Means clustering model with five clusters.
7. **Model Evaluation:** Evaluate the final clustering model using the Silhouette Score.
8. **Cluster Visualization:** Visualize the identified customer segments using a scatter plot.
9. **Customer Profiling:** Analyze customer distribution, average income, spending score, age, and gender across clusters.
10. **Results Export:** Export the dataset with assigned cluster labels as a CSV file.

## Model Evaluation

### Optimal Number of Clusters

The Elbow Method was used to examine the Within-Cluster Sum of Squares (WCSS) for different cluster counts.

The Silhouette Score was also calculated for cluster counts ranging from 2 to 10 to compare clustering quality.

Based on the comparison, **K = 5** achieved the highest Silhouette Score among the tested values.

### Final Model Performance

- **Algorithm:** K-Means Clustering
- **Number of Clusters:** 5
- **Silhouette Score:** 0.5547

The Silhouette Score ranges from -1 to +1. A score of approximately 0.5547 indicates a reasonable level of cluster cohesion and separation for this dataset.

The evaluation supports the selection of five customer segments among the tested cluster counts.

## Visualizations

### 1. Elbow Method

![Elbow Method](images/elbow_method.png)

### 2. Customer Segmentation

![Customer Segments](images/customer_segments.png)

### 3. Customer Distribution

![Customer Distribution](images/customer_distribution.png)

### 4. Gender Distribution

![Gender Distribution](images/gender_distribution.png)

### 5. Age Distribution

![Age Distribution](images/age_distribution.png)

## Customer Segments & Business Insights

The K-Means model identified five distinct customer segments based on annual income and spending score.

| Cluster | Customer Segment | Average Income (k$) | Average Spending Score | Average Age |
|---|---|---:|---:|---:|
| 0 | Average Customers | 55.30 | 49.52 | 42.72 |
| 1 | Premium Customers | 86.54 | 82.13 | 32.69 |
| 2 | High-Spending, Lower-Income Customers | 25.73 | 79.36 | 25.27 |
| 3 | High-Income, Low-Spending Customers | 88.20 | 17.11 | 41.11 |
| 4 | Low-Income, Low-Spending Customers | 26.30 | 20.91 | 45.22 |

### Key Business Insights

- **Cluster 0 – Average Customers:** Customers with moderate annual income and spending scores, representing the largest segment.
- **Cluster 1 – Premium Customers:** Customers with high annual income and high spending scores, representing a potentially valuable customer segment.
- **Cluster 2 – High-Spending, Lower-Income Customers:** Customers with lower annual income but relatively high spending scores.
- **Cluster 3 – High-Income, Low-Spending Customers:** Customers with high annual income but low spending scores, representing a potential opportunity for targeted engagement.
- **Cluster 4 – Low-Income, Low-Spending Customers:** Customers with lower annual income and lower spending scores.

These segments provide a basis for understanding customer spending patterns and exploring potential marketing strategies.

### Demographic Observations

- **Age Profile:** Cluster 2 has the youngest average age (25.27 years), followed by Cluster 1 (32.69 years).
- **Gender Distribution:** Female customers are more numerous in Clusters 0, 1, 2, and 4, while Cluster 3 has more male customers.
- **Age Variation:** Cluster 1 has a narrower age range (27–40 years), whereas Cluster 0 has a wider range (18–70 years).

These observations provide additional demographic context for understanding the identified customer segments.

## How to Run the Project

The project is developed using Google Colab and can be executed directly in a browser.

### Prerequisites

- A Google account.
- Access to Google Colab.
- The Mall Customers dataset (`Mall_Customers.csv`).

### Execution Steps

1. Clone or download this repository to your local machine.
2. Open `Customer_Segmentation_KMeans.ipynb` in Google Colab.
3. Upload the `Mall_Customers.csv` dataset when prompted by the notebook.
4. Execute the notebook cells sequentially, starting from the beginning.
5. Explore the generated visualizations, customer segments, and model evaluation results.
6. The clustering results are exported as `Customer_Segmentation_Results.csv`.

**Note:** The exported results are saved in the Google Colab runtime. Download the CSV file if you want to retain a local copy. Runtime files may be lost when the session ends or resets.

## Limitations & Future Improvements

### Limitations

- The clustering model uses only Annual Income and Spending Score to identify customer segments.
- The analysis is based on a dataset of 200 customer records, which may not represent a larger or more diverse customer population.
- K-Means requires the number of clusters to be specified in advance.
- Cluster labels represent group assignments and do not indicate a ranking or priority.
- The analysis identifies patterns in the available data but does not establish the reasons behind customer spending behaviour.

### Future Improvements

- Explore additional customer attributes and behavioural features for more comprehensive segmentation.
- Compare K-Means with other clustering algorithms such as Hierarchical Clustering and DBSCAN.
- Investigate different clustering evaluation metrics to assess segmentation quality.
- Develop an interactive dashboard using Power BI or Streamlit to explore customer segments.
- Explore additional customer data to validate whether the identified segments remain consistent across larger datasets.
