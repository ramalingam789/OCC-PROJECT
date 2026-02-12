Customer Segmentation and Visualization using Basic Machine Learning

Project Overview

This project performs customer segmentation using the K-Means clustering algorithm. The objective is to group customers into different segments based on their demographic and spending behavior. The project includes data preprocessing, clustering, evaluation, and visualization of the results.

Objectives

* Perform exploratory data analysis
* Preprocess customer data
* Apply feature scaling
* Determine optimal number of clusters
* Implement K-Means clustering
* Visualize customer segments
* Interpret business insights

Dataset Used

Mall Customer Segmentation Dataset

Features:

* CustomerID – Unique identifier
* Gender – Male or Female
* Age – Customer age
* Annual Income (k$) – Annual income in thousands
* Spending Score (1-100) – Score assigned based on spending behavior

Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

Methodology

1. Data Preprocessing

   * Loaded dataset
   * Checked for missing values
   * Selected relevant features
   * Applied StandardScaler for feature scaling

2. Finding Optimal Clusters

   * Used Elbow Method to determine suitable number of clusters
   * Evaluated clustering performance using Silhouette Score

3. Clustering

   * Applied K-Means algorithm
   * Assigned cluster labels to customers

4. Visualization

   * Created scatter plots to visualize clusters
   * Used PCA for dimensionality reduction and better visualization

Results

* The optimal number of clusters identified was 5
* The Silhouette Score indicates good separation between clusters
* Customers were grouped into meaningful segments based on income and spending patterns

Business Insights

* High income and high spending customers can be targeted as premium customers
* High income but low spending customers can be targeted with promotional offers
* Low income and low spending customers can be targeted with budget-friendly products
* Customer segmentation helps improve marketing strategies and customer retention

Project Structure

Customer_Segmentation.ipynb
Mall_Customers.csv
README.md

How to Run the Project

1. Open Jupyter Notebook
2. Open the file Customer_Segmentation.ipynb
3. Run all cells sequentially
4. View clustering results and visualizations

Future Enhancements

* Build an interactive dashboard
* Deploy as a web application
* Apply advanced clustering algorithms
* Use additional features such as purchase history
* Perform predictive analytics

