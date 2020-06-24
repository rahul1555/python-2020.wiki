**ICP 5**

**Rahul babu bichinepally**

**class id:5**

**Lesson Overview:**
In this lesson we will review regression techniques .Regression techniques

a.Linear Regression

b.Multiple Regression

**Programming elements:** Linear Regression and Data Analysis

**Source Code:** https://umkc.box.com/s/0v0tsif4b8gm9fecx4xhwvfs2xqbgfzw

**In class programming:**

1.Delete all the outlierdata for the GarageArea field 

Imported the required libraries like pandas, numpy and matplotlib. Read the dataset (csv) file into DataFrame using the Pandas read_csv method.Once the data is imported, we selected the features GarageArea in which we need to remove the the outliers.We can use the scatter plot to observe the outliers.We use this as the cut off and will eliminate the outliers if the value is less than the lower cut off and more than the higher cut off.
![](https://github.com/rahul1555/python-2020/blob/master/ICP5/documentation/Annotation%202020-06-23%20200635.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP5/documentation/Annotation%202020-06-23%20200726.png)

2. Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score.

Regression is a method used to predict the future value based on the past data. For the Multiple linear regression, there will be many independent features which effect the Dependent variable or target.For the given dataset, to develop the Multiple linear regression model we used the LinearRegression class available in scikit-learn library.Once the required libraries and dataset are imported, we check for the null values in the dataset and also the top 3 correlated features which effect the target more.Later we split the entire data into two sets Training and testing sets, using the training set we train the model and once the model is trained, we make use of testing data to predict the data.We can compare the predicted data with actual values and can calculate the RMSE and R2 score.

![](https://github.com/rahul1555/python-2020/blob/master/ICP5/documentation/Annotation%202020-06-23%20200819.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP5/documentation/Annotation%202020-06-23%20200833.png)

