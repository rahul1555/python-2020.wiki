**ICP 6**

**Rahul babu bichinepally**

**class id:5**

**Lesson Overview:**
In this lesson, we will focus on clustering techniques. Clustering using KMeans and Dimension reduction using PCA.

**Use Case Description:** KMeans Clusteringand PCA

**Programming elements:** KMeans Clusteringand Data Analysis

**Source Code:** https://umkc.box.com/s/pgqpapgr12wyuj63sgs3162wztpe3q77

**In class programming:**

1.Apply K means clustering in this data set provided below :https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy
* Remove any null values by the mean.
* Use the elbow method to find a good number of clusters with the KMeans algorithm

2.Calculate the silhouette score for the above clustering

3.Try feature scaling to see if it will improve the Silhouette score

4.Apply PCA on the same dataset.

5.Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?
* You can try different variation like PCA+KMEANS , SCALING+PCA+KMEANS. 

6.Visualize the clustering of first bonus question

first, we will import the libraries like numpy,pandas and etc. from sklearn cluster import KMeans. then we will Import Dataset and Replacing null values with mean. them by using Elbow Method to determine K value. then we will KMeans Model without scaling and calculate the score.afterwords,with using scaling with kmeans and calculate the score. 

then by using PCA in both without and with scaling, the score is calculated and compared.

![](https://github.com/rahul1555/python-2020/blob/master/ICP6/documentation/Annotation%202020-06-25%20134840.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP6/documentation/Annotation%202020-06-25%20134856.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP6/documentation/Annotation%202020-06-25%20134916.png)
![](https://github.com/rahul1555/python-2020/blob/master/ICP6/documentation/Annotation%202020-06-25%20134959.png)