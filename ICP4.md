****Python and Deep Learning: Special Topics****

****Harish Tata****

****Class ID: 37****

# Objectives:
1. Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?
2. Implementing Naive Bayes, linear SVM, SVM with RBF kernel
Use dataset available in "https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd"

## Finding the correlation
* Imported the data using pathlib and pandas and created a data frame
* Selected the Survived and Sex columns from the data and grouped by sex to find out the higher correlation.
* We can see that Female category has a higher value
### Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/Survived_code.PNG)
### Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/Survived_Output.PNG)

## Naive Bayes
* Imported the required libraries i.e GaussianNB from Naive_bayes, pandas, accuracy_score, pathlib
* Created a data frame with the dataset glass.csv
* Divided the dataset into the dependent variable and independent variables
* The dependent variable is "Type"
* Divide the data set into X_train, X_test, y_train, and y_test with the 30% test data and 70% train data
* Initialize the GaussianNB classifier
* Fit the train data to the classifier
* Predict the independent variable for both the train and test data
* Now calculate the accuracy_score by giving the pred and true values of the train and test data
### Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/Naive_Bayes_code.PNG)
### Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/Naive_Bayes_Output.PNG)

## SVM - Linear
* Imported the required libraries i.e SVC, pandas, accuracy_score, pathlib
* Created a data frame with the dataset glass.csv
* Divided the dataset into the dependent variable and independent variables
* The dependent variable is "Type"
* Divide the data set into X_train, X_test, y_train, and y_test with the 30% test data and 70% train data
* Initialize the SVM classifier With "Linear Kernel"
* Fit the train data to the classifier
* Predict the independent variable for both the train and test data
* Now calculate the accuracy_score by giving the pred and true values of the train and test data
### Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/SVC_Linear_Code.PNG)
### Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/SVC_Linear_Output.PNG)

## SVM - RBF
* Imported the required libraries i.e SVC, pandas, accuracy_score, pathlib
* Created a data frame with the dataset glass.csv
* Divided the dataset into the dependent variable and independent variables
* The dependent variable is "Type"
* Divide the data set into X_train, X_test, y_train, and y_test with the 30% test data and 70% train data
* Initialize the SVM classifier With "RBF Kernel"
* Fit the train data to the classifier
* Predict the independent variable for both the train and test data
* Now calculate the accuracy_score by giving the pred and true values of the train and test data
### Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/SVC_RBF_Code.PNG)
### Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP4/Docs/SVC_RBF_Output.PNG)

# We can conclude that SVM with the Linear Kernel has better accuracy compared to Naive Bayes and RBF Kernel