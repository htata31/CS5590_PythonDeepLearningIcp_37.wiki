****Python and Deep Learning: Special Topics****

****Harish Tata****

****Class ID: 25****

# Objectives:
1. State differences between Python 2 and Python 3 version.
2. Input the string “Python” as a list of characters from the console, delete at least 2 characters, reverse the resultant string and print it. 
* Sample input:
* python
* Sample output:
* ntyp
3. Take two numbers from the user and perform arithmetic operations on them.
4. Write a program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’ without using regex.
* Sample input:
* I love playing with python
* Sample output:
* I love playing with pythons


## Differenced between python 2 and 3

**Python2**
* Started in mid 2010
* Integer division 5/2=2
* Print statement ex: print "hello"
* It uses xrange and range functions
* Here raw_input returns a string and input() tries to run the input as a python expression

**Python3**
* Started in early 2014
* Integer division 5/2=2.5
* Print statement ex: print ("hello")
* It has no xrange function
* Here input() returns a string always

## Deleting at least 2 chars and Reverse the string
### Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP1/Docs/Reverse_String_Code.PNG)

* Reverse string function is called
* Input is taken from the console
* last and last but second chars are removed (remove function is called)
* Reverse the string by calling reverse function

### Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP1/Docs/Reverse_String_output.PNG)

![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP1/Docs/Reverse_String_output1.PNG)

## Arithmetic Operations
### Code
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP1/Docs/Arithmetic_code.PNG)

* Take 2 numbers from the console
* Call the arithmetic operation functions i.e add, subtract, multiply, divide

### Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP1/Docs/Arithmetic_Output.PNG)

## Replacing python with pythons
### Code

![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP1/Docs/Replaced_String_Code.PNG)

* Take the string from the console
* convert into lower case
* Replace the "python" with "pythons" by using replace method

### Output
![](https://github.com/htata31/CS5590_PythonDeepLearningIcp_37/blob/master/ICP1/Docs/Replaced_String_Output.PNG)


