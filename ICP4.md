**python-2020 ICP4**

**Rahul babu Bichinepally**

**class id:5**

in this ICP , we will look into classification which is an part supervised learning of machine learning. in the icps we have used naive bayes and support vector machines(svm) types of classification to predict the outputs of the data.

**In class programming: **

1. find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?

in this task we have been given two .csv files. in this we have to find the no.of survived in titanic . by taking the .csv into think and test files. first we drop the survived column from x think and place in y think .then we train the model then compare it with test file . then we get the output from the model.
![](https://github.com/rahul1555/python-2020/blob/master/ICP4/documentation/Annotation%202020-06-18%20181602.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP4/documentation/Annotation%202020-06-18%20181624.png)

2. Implement Naïve Bayes method using scikit-learn libraryUse dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kdUse train_test_splitto create training and testing part

we first import the libraries from sklearn and files are read using pandas.the we divide the data into thinking and testing files .then we train the thinking model by using gaussianmodel and compare it with testing model to predict the output. then by get the accuracy by comparing them.
![](https://github.com/rahul1555/python-2020/blob/master/ICP4/documentation/Annotation%202020-06-18%20181640.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP4/documentation/Annotation%202020-06-18%20181652.png)

3. Implement linear SVMmethodusing scikit libraryUse the samedataset aboveUse train_test_splitto create training and testing partEvaluate the model on testing partusing score 

in this we use CSV method to predict the value.here, the linear method of Csv is used.then by following the think and test files and compare the values . then the accuracy is known by comparing the values.
![](https://github.com/rahul1555/python-2020/blob/master/ICP4/documentation/Annotation%202020-06-18%20181759.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP4/documentation/Annotation%202020-06-18%20181812.png)

Compared the two models and observed that the Linear SVM has better accuracy compared to Gaussian NB as it takes all features as independent, whereas SVM looks at the interactions between them to a certain degree