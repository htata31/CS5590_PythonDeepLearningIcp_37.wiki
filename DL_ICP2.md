Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Using the history object in the source code, plot the loss and accuracy for both training data and validation data. (try to analyze if the model had the overfitting or not?)
1. Plot one of the images in the test data, and then do inferencing to check what is the prediction of the fitted model on that single image in the test data
1. We had used 2 hidden layers and RELU activation. Try to change the number of hidden layers and the activation to TANH or sigmoid and see what happens

## Import Data
* Import the necessary Packages required 
* Import the minst data and load all of the train and test data(including images and labels).
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Import_data.PNG)
## Reshaping
* Reshaping the array to 4-dims so that it can work with the Keras API
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Reshaping.PNG)
## Scaling
* Scaling is to normalize the data and it is required in a neural network
* This can be achieved by dividing it with 255 (it is the difference of the max RGB and min RGB)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Scaling_data.PNG)
## Model
* Deep learning model with one hidden layer with activation function "RELU"
* The activation function in the output layer is "softmax" because the target is multi-classification
* The hyperparameters are as follows epochs=20, batchsize=256, optimizer is rmsprop
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Softmax_code.PNG)
### Accuracy
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Softmax_Accuracy.PNG)
## Accuracy and Loss plot for the history Object
* The accuracy and the loss is plotted for the train and the validation data
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Accuracy_plot.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Loss_Plot.PNG)
## Model with Tanh Activation Layer
* Deep learning model with one hidden layer with activation function "tanh" and "relu
* The activation function in the output layer is "softmax" because the target is multi-classification
* The hyperparameters are as follows epochs=20, batchsize=256, optimizer is rmsprop
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Tah_model.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Tah_Accuracy.PNG)
## Model with Sigmoid Activation Layer
* Deep learning model with one hidden layer with activation function "relu" and "sigmoid"
* The activation function in the output layer is "softmax" because the target is multi-classification
* The hyperparameters are as follows epochs=20, batchsize=256, optimizer is rmsprop
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Sigmoid_model.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Sigmoid_Accuracy.PNG)
## Plot and Predict the image in the test data
* Plot one image from the test data
* Predict the label of the test data and verify it
* Here the Accuracy is 100% because predicted label is correct
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Testdata_prediction.PNG)
## Without Scaling
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Without_Scalling_Code.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP2/Docs/Without_Scalling_Acc.PNG)
## Conclusion
1. The Accuracy with RELU activation layer is 98.07%
1. The Accuracy with RELU and TANH activation layer is 96.57%
1. The Accuracy with RELU AND SIGMOID activation layer is 96 %
1. The Accuracy of the model without scaling is 40.5%


