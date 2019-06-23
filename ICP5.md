Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).

* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

2. Create Multiple Regression for the “wine quality” dataset. In this data set, “quality” is the target label. Evaluate the model using RMSE and R2 score. 

**You need to delete the null values in the data set

**You need to find the top 3 most correlated features to the target label(quality)

# Removing the Outliers
* Imported the required libraries  pandas, matplotlib, pathlib
* Created a data frame with the dataset Dataset1/train.csv
* Do the Scatter plot for the Garage values and the sales price to know the anomalies.
* See the plot most of the points are between 200 and 1000.
* Now remove the outliers which are below 200 and above 1000.
* Plot it after removing the outliers.

## Source Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP5/Docs/Outliers_Code.PNG)
## output
### Garrage Values
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP5/Docs/Garrage_values.PNG)
### With Anamolies
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP5/Docs/Anomalies_plot.PNG)
### Without Anamolies
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP5/Docs/Without_Anomalies.PNG)

# Multiple Regression- R2 and RSME Score
* Imported the required libraries  pandas, matplotlib, pathlib
* Created a data frame with the dataset Dataset1/winequality_red.csv
* Now find the top 3 correlated features with the target
* Check for the null values in the dataset and remove it from the data set
* Divided the dataset into the dependent variable and independent variables
* Divide the data set into X_train, X_test, y_train, and y_test with the 33% test data and 67% train data.
* Initialize the linear model.
* Fit the train data to the model.
* Now calculate the R^2  and RSME score for the model.

## Source Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP5/Docs/Multiple_Regression_Code.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP5/Docs/Multiple_Regression_Code1.PNG)

### Note
The value of RMSE should be as minimal as possible and the value of R2 should be near to 1.

## output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP5/Docs/Multiple_Regression_Output.PNG)

