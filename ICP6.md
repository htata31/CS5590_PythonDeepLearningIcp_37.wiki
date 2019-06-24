Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Apply K means clustering in this data set provided below:
https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy
Remove any null values by the mean.
Use the elbow method to find a good number of clusters with the KMeans algorithm

2. Calculate the silhouette score for the above clustering

3. Apply PCA on the same dataset.

# Clustering
* Import the required libraries like seaborn, pandas, matplotlib, kmeans, pathlib
* Load the data set into a data frame with the help of path lib.
* For better information print the tenure counts
* Now find the null counts in the data set.
* After printing the null counts we will get to know that Minimum_Payments and Credit_limit have the null value.
* Replace it with the mean of the respective feature.
* Divide the data set into train and test.
* Now with the elbow method, we will find the optimal number of cluster
* As you can see the plot, 3 is the optimal number of clusters.
* Now calculate the silhouette_score for 3 clusters by doing KMeans for 3 clusters.
* Apply the Standardization and apply PCA for the results obtained from standardization.
* For the results obtained from PCA, check if the score is improving or not.

## Source Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/Clustering_Code1.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/Clustering_Code2.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/Clustering_Code3.PNG)
## Output
### Elbow Plot
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/Elbow_Plot.PNG)
### Null counts
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/NullCount.PNG)
### After PCA 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/PCA_RESULT.PNG)
### silhouette_score before sandardization 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/Before.PNG)
### silhouette_score after sandardization 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP6/Docs/After.PNG)