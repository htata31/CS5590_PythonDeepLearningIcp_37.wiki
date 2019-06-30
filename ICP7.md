Python and Deep Learning: Special Topics

Harish Tata

Class ID: 37

# Objectives:
1. Extract the following web URL text using BeautifulSouphttps://en.wikipedia.org/wiki/Google 
2. Save it in input.txt
3. Apply the following on the text and show output:
   * Tokenization
   * POS
   * Stemming
   * Lemmatization 
   * Trigram
   * Named Entity Recognition	
4. Change the classifier in the given code to
   * KNeighborsClassifierand see how accuracy changes
   * change the TFIDF vectorizer to use bigram and see how the accuracy changes    TfidfVectorizer(ngram_range=(1,2))
   * Put argument stop_words='english'and see how accuracy changes.

# Scraping
# Code
1. Import the required packages beautiful soup and requests
1. Request the URL
1. Parse the webpage with the html parser
1. Extract the text by specifying the class mw-parser-output
1. Get the text and write into the input.txt file
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/Scraping_Code.PNG)
# Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/Scraping_output.PNG)

# NLTK
# Code
1. Import the Packages word_tokenize,sent_tokenize, WordNetLemmatizer, PorterStemmer, ne_chunk
1. Before importing download the necessary packages from nltk
1. Take the text from which has been extracted with the scrapping code
1. Do the word tokenization and sentence tokenization
1. Now give the tokens as the input and find the trigrams in it by specifying the no. of grams = 0
1. Give the word tokens as an input and perform the Lemmatization and Stemming on it.
1. Now find the POS and NOR by giving the word tokens as an input
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/nltk_import_code.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/Tokenize_trigram_code.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/Lemma_Stem_code.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/POS_NOR_code.PNG)
# Output
## Tokens
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/word_sent_tokens_output.PNG)
## Lemma and Stemming
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/Lemma_stem_output.PNG)
## POS and NOR
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/POS_NOR_output.PNG)

# TDIDF
# Code
1. Import the necessary packages required
1. Fetch the train and test data set of 20newsgroups from the sci-kit learn
1. Convert the collection of raw documents from train dataset to a matrix of TF-IDF features with the help of TfidfVectorizer
1. Convert it normally, with bigram and stop words with "English".
1. Initialize the Knn classifier
1. After converting fit the train data with the Knn Classifier  
1. Now predict the values on the test data which is present in the 20newsgroups 
1. Calculate the accuracy scores with the true test data and the predicted values.
1. Repeat the process with other 2 vectors and check the accuracies which are coming good.
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/vectorizer_import_code.PNG)
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/vectorizer%20code.PNG)

# Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP7/Docs/TFIDF_output.PNG)