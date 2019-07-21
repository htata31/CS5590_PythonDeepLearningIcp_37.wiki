Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Follow the instruction below and then report how the performance changed. (apply all at once).
1. Visualize the graph and loss with TensorBoard
1. predict the first 4 images of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

## Import Data
* Import the necessary Packages required 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Import_Statements.PNG)
* Import the cifar dataset and load all of the train and test data.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Load_data.PNG)
## Normalize
* Caling is to normalize the data and it is required in a neural network
* This can be achieved by dividing it with 255 (it is the difference of the max RGB and min RGB)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Normalize.PNG)
## Encoding 
Doing One hot Encoding for the 10 classes present in the dataset
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Encoding.PNG)
## Model1
* Create a convolution layer with activation "Relu" input shape (3,32,32)
* Add a dropout layer with 0.2
* Add a Conv2d Hidden layer with activation function "Relu" and with 32 neurons 
* Do the max pooling with (2,2) size.
* Now Flatten the size of the input
* Add a dense hidden layer with activation function "Relu"
* The activation function in the output layer is "softmax" because the target is multi-classification
* The hyperparameters are as follows epochs=2, Lrrate=0.01, optimizer is "SGD" 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Model1_code.PNG)

## Model2
* Create a convolution layer with activation "Relu" input shape (3,32,32) with 32 neurons with strides(3,3)
* Add a dropout layer with 0.2
* Add a Conv2d Hidden layer with activation function "Relu" and with 32 neurons 
* Do the max pooling with (2,2) size.
* Now Flatten the size of the input
* Add a convolution layer with activation "Relu" input shape (3,32,32) with 64 neurons with strides(3,3)
* Add a dropout layer with 0.2
* Add a Conv2d Hidden layer with activation function "Relu" and with 64 neurons 
* Do the max pooling with (2,2) size.
* Now Flatten the size of the input
* ADD a convolution layer with activation "Relu" input shape (3,32,32) with 128 neurons with strides(3,3)
* Add a dropout layer with 0.2
* Add a Conv2d Hidden layer with activation function "Relu" and with 128 neurons 
* Do the max pooling with (2,2) size.
* Now Flatten the size of the input
* Add a dense hidden layer with activation function "Relu"
* The activation function in the output layer is "softmax" because the target is multi-classification
* The hyperparameters are as follows epochs=2, Lrrate=0.01, optimizer is "SGD"
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Model2_code.PNG)

## HyperParameters code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Compile_model_hyperparameters.PNG)
## Fit Code
* Fitting the model with both train and the test data and adding the tensorboard callback to it for showing the accuracy and loss plots in tensorboard.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Model_fit.PNG)
## Accuracies
### Model1
* The Accuracy for model1 is 48.90%.

![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Model1_accuracy.PNG)
### Model2
* The Accuracy for model1 with adding conv2d layers with variation in the number of neurons is 36.89%.

![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Model2_Accuracy.PNG)
## Tensorboard
* Here is the code for loading the tensorboard in google colab and following are the graphs of accuracy and loss.

![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Load_tensorboard_code.PNG)
### Accuracy
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Acc_tensorboard.PNG)
### Loss
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Loss%20plot.PNG)
## Predict 4 images from the Test dataset
* Code for predicting the results of 4 images in the test data set with the model already got trained
* As you can see the result the second vector is one hot encoded
* It shows 1 that is the class it is representing
* Check the same index value in the predicted values it should be highest compared to other 9 values then it is predicted correctly.
* The third image has 1 for the 9th class and see the values in the predicted values, it is the highest values.
* The 3rd image got predicted correctly.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP4/Docs/Predict4_data.PNG)
## Conclusion
* The Model1 has better accuracy compared to model 2.