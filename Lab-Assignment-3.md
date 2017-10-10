# Task 1
Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with linear regression. Some examples are:

* Predicting weather
* Predicting salary according to age

You can also pick dataset of your own.

### Solution:
We have chosen the Boston housing prices dataset for our linear regression routine. The following code gives our implementation.

`from sklearn.linear_model import LinearRegression`
`from sklearn.datasets import load_boston`
`from sklearn.cross_validation import train_test_split`

`# Loading the dataset`
`data_boston = load_boston()`
`print(data_boston.data.shape)`

`x = data_boston.data`
`y = data_boston.target`
`print(x.shape,y.shape)`

`# Splitting the data into train and test sets`
`x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)`

`# Creating the linear regression model`
`model = LinearRegression()`
`mod_fit = model.fit(x_train,y_train,sample_weight=None)`

`# Predicting using the linear regression model`
`train_pred = mod_fit.predict(x_train)  # Prediction on the training set`
`print(mod_fit.score(x_train,y_train))`

`test_pred = mod_fit.predict(x_test)  # Prediction on the test set`
`print(mod_fit.score(x_test,y_test))`

Screenshot giving the accuracy on the training and test sets of our linear regression model is given below.

![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/Lab%203/Prob_1_screenshot.jpg)

# Task 2
Implement Kmeans clustering on customers.csv file provided into five clusters.
Dataset link: https://umkc.box.com/s/ksnolajzn2gzo1723grj4hztm7rc9pu9

### Solution:
After reading in the given dataset using the pandas module, it was modified for clustering. The code implementing the clustering is given below.

`import numpy as np`
`import matplotlib.pyplot as plt`
`import pandas as pd`

`from sklearn.cluster import KMeans`

`# Loading in the csv file`
`customers = pd.read_csv('Customers.csv')`
`X = np.array([customers['CustomerID'],customers['Age'],customers['Annual Income'],customers['Spending Score']])  # Manipulating the data`
`X = X.T  # To make sure the columns represent features`

`# Creating the clustering model`
`model = KMeans(n_clusters=5,random_state=0)`

`# Fitting the clustering model`
`mod_fit = model.fit_predict(X)`
`centers = model.cluster_centers_  # Obtaining the centroids`

`# Plotting the clusters and centroids`
`scat = plt.scatter(X[:,2],X[:,3],c=mod_fit)`
`cent = plt.scatter(centers[:,2],centers[:,3],c='k',marker='o', linewidth = 7)`
`plt.title('Clusters of Customers')`
`plt.xlabel('Annual Income k$')`
`plt.ylabel('Spending Score(1-100)')`
`plt.show()`

The clustering output is given in the figure below.
![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/Lab%203/Prob_2_screenshot.jpg)

# Task 3
Implement SVM classification, 
1. Choose one of the dataset using the datasets features in the scikit-learn(you should not select the same dataset in the class)
2. Load the dataset
3. According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)
4. Fit the model on the training data
5. First apply linear kernel
6. Apply the accuracy 
7. Then apply RBF kernel instead of linear
8. Report your view if changing the kernel affect the accuracy of your model

### Solution:
We have used the wisconsin breast cancer dataset to implement our SVM on. The code for our implementation is given below.

`from sklearn.datasets import load_breast_cancer`
`from sklearn import metrics`
`from sklearn.cross_validation import train_test_split`
`from sklearn import svm`

`# Loading the dataset`
`breastcancerdataset = load_breast_cancer()`

`# Obtaining observations and responses`
`x = breastcancerdataset.data`
`y = breastcancerdataset.target`

`# Splitting the dataset into train and test sets`
`x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)`

`# Creating the linear model`
`linear_model = svm.SVC(kernel='linear')`

`# Model fit and testing`
`lin_fit = linear_model.fit(x_train,y_train)`

`# Prediction with test data`
`lin_pred = lin_fit.predict(x_test)`

`# Calculating the accuracy`
`print(metrics.accuracy_score(y_test,lin_pred))`

`# Creating the rbf model`
`rbf_model = svm.SVC(kernel='rbf')`

`# Model fit and testing`
`rbf_fit = rbf_model.fit(x_train,y_train)`

`# Prediction with test data`
`rbf_pred = rbf_fit.predict(x_test)`

`# Calculating the accuracy`
`print(metrics.accuracy_score(y_test,rbf_pred))`

First, we apply the linear kernel in the training of the SVM and obtain the accuracy. We repeat the same process using the RBF kernel. The accuracy of the RBF kernel is far lower than the linear and it behaves like a majority predictor, predicting, in this case, all outputs as 1 on the test data input. The accuracy therefore comes to around 0.55.

![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/Lab%203/Prob_3_screenshot.jpg)

# Task 4
Write a program  
Take Input of the project is one text file. Use the simple approach below to summarize a text file:
* Read the file
* Using Lemmatization, apply lemmatization on the remaining words
* Using POS, remove all the verbs
* Calculate the word frequency of the remaining words
* Choose top five words that has been repeated most
* Go through the original text that you had in the file
* Find all the sentences with those most repeated words
* Extract those sentences and concatenate
* Enjoy the summarization
