Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Add a hidden layer
1. Visualize the input and reconstructed representation with matplotlib.
1. Visualize the input, noisy input, and recontructed noisy input with matplotlib
1. Plot Loss and Accuracy using the history object

## Import Statements
* Import all the packages required for this usecase
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Import.PNG)
## Model1 with Hidden Layer
* Add one more hidden layer to autoencoder.
* From the above code one hidden layer is added to the side of encoder and one to the side of decoder.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Model.PNG)
## Dataset Division & Fit Data
* Divide the dataset into train and test data and fit the model.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/fit_data.PNG)
## Visualize the Input and Reconstructed representation of Images
* The input and reconstructed representation of the autoencoder.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_images1_code.PNG)
### Results
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_images1.PNG)
## Loss and Accuracy Plot
### Accuracy
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_Accuracy1.PNG)
### Loss
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_Loss1.PNG)
## Add Noisy Factor
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Noise_Factor.PNG)
## Fit Data
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/fit_data2.PNG)
## Visualize the Input and Reconstructed representation of Images
* The input and noisy images and noisy reconstructed representation of the autoencoder.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_images2_code.PNG)
### Results
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_images2.PNG)
## Loss and Accuracy Plot
### Accuracy
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_Accuracy2.PNG)
### Loss
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/DL_ICP6/Docs/Plot_Loss2.PNG)