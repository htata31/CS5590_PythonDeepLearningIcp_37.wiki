Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. In the code provided there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run
1. Add embedding layer to the model, did you experience any improvement?
1. Apply the code on 20_newsgroup data set we worked in the previous classes from sklearn.datasets importfetch_20newsgroupsnewsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)

## Import Data
* Import the necessary Packages required 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Import_Statements.PNG)
* Import the imdb data and load all of the train and test data(including images and labels).
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Import_Data.PNG)
### Encoding 
Label Encoding for the target variable to transform into numerical data
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Label_Encoding.PNG)
## Tokenized Data
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Tokenized_data.PNG)
## Model
* Deep learning model with one hidden layer with activation function "relu"
* The activation function in the output layer is "softmax" because the target is multi-classification
* The hyperparameters are as follows epochs=5, batchsize=256, optimizer is "Adam"
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Model.PNG)
* Accuracy of the model is
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Model_Accuracy.PNG)
## Accuracy and Loss plot for the history Object
* The accuracy and the loss is plotted for the train and the validation data.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Plot_code.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Model_Accuracy_Plot.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Model_Loss_Plot.PNG)

##  Add embedding layer
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/Embedded_model_code.PNG)
* Accuracy is 39%

## Model with Newsgroup dataset
* Import the newsgroup data into the data frame
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/fetchgroup_import_data.PNG)
## Model
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP3_1/Docs/newsgroup_model.PNG)
* Accuracy is 5.7%