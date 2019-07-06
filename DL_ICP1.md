Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Use the use case in the class:
a. Add more Dense layer to the existing code and check how the accuracy changes.

2. Change the data source to Breast Cancer dataset 
a.available in the source folder and make required changes Breast Cancer dataset is designated to predict if a patient has Malignant (M) or Benign = Bcancer

# Add Dense Layer 
* Import all the packages which are needed like path, pandas, sequential, dense and activation from Keras
* Load the diabetes dataset into a data frame
* Divide the dataset into train and test using train_test_split with the test size of 25% 
* Initially, there was only one hidden layer and the accuracy was 60.6%
* After adding 2 hidden layers and changing the number of units(dimensionality of the output space) to 40
* The Accuracy got increased to 70.8%
* Tried with different options of hidden layers but adding this 2 hidden layers has improved the accuracy.
# Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP1/Docs/NN1_Code.PNG)
# Output
## Accuracy for Initial Neural network
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP1/Docs/NN1_Output1.PNG)
## Accuracy After adding a hidden layer
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP1/Docs/NN1_Output2.PNG)

# Breast Cancer Dataset
* Import all the packages which are needed like path, pandas, sequential, dense and activation from Keras
* Load the breast cancer dataset into a data frame
* Before the splitting of train and test split the target feature values are in the string , a neural network takes only numerical values so the feature has to be encoded. Since the feature is binary class so I have assigned the 2 classes with 0 and 1.
* Divide the dataset into train and test using train_test_split with the test size of 25% 
* Add 2 hidden layers and changing the number of units(dimensionality of the output space)
* The Accuracy is 38.4%

# Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP1/Docs/NN2_Code.PNG)
# Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP1/Docs/NN2_Output.PNG)