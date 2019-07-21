Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)
1. Apply GridSearchCV on the source code provided in the class
1. Apply the code on spam data set available in the source code (text classification on the spam.csv data set)

## Import Data
* Import the necessary Packages required 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Import_statements.PNG)
* Import the sentiment dataset and load all of the train and test data
* Make the text to lower and remove the text which is other than letters and numbers.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Import_data.PNG)

## Tokenization
* Take the text and tokenize the words.
* We use fit_on_text which means that it will make a dictionary of words will a number as a value
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Tokenizing_code.PNG)
## Model
* Create a model with and embedded layer with embed dimension =128, max features=2000 and input shape
* Add an LSTM layer with dropout -0.2 and recurrent dropout=0.2
* Add a dense layer with activation function "Softmax"(This is the output layer)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Model1_code.PNG)
## Encoding
* As the sentiment column is categorical, It has to be encoded so label encoder is used
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Encoding_hyperparameters_code.PNG)
## Encoded Values
* The encoded values are
0- negative

1- neutral

2- positive
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Sentiment_Encode.PNG)
## Accuracy and Loss
The accuracy and loss of the model are 67.6% and 81%
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Accuracy.PNG)
## Save and Load Model
Now Save the model into the drive, with name final.h5 and load the model. 
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Save_Load_model.PNG)
## Prediction on text
### Encoded
* The encoded values are
0- negative

1- neutral

2- positive
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Sentiment_Encode.PNG)
* With the model loaded predict the text to which class it belongs
* From the following, we can say that it belongs to the neutral class
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Sentiment_Prediction.PNG)
## GridSearchCv
* It has the provision of providing different hyperparameters
* It auto-tunes the parameters, takes the best hyperparameters and gives the best result
* The best accuracy is 67.2% with batch size=64, epochs=2
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Grid_Search_code.PNG)
## Model2 
* Load the Spam dataset and create the same model which is done above
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Spam_model.PNG)
The accuracy and loss of the model are 98% and 83%
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP5/Docs/Spam_model_Accuracy.PNG)

