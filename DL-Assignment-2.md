# Introduction
We performed a multi-class text classification (sentence classification) in order to classify the crime statistics provided on the San Francisco crime data set on https://www.kaggle.com/c/sf-crime/data

# Objectives
* Classify the data into 39 classes
* Build the model primarily with CNN in Tensorflow

# Approaches/Methods
Some examples from the dataset used are given as follows.
![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/DL%20Assignment%202/example_dataset.jpg)

The training is performed using the train.py script on the train.csv.zip data and with the parameters contained in training_config.json. A screenshot showing the result of the training is given below.
![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/DL%20Assignment%202/trained_cnn.jpg)

After completion of training, the model is used for prediction using predict.py on the new data contained in small_samples.csv. An output screenshot of this prediction is given below.
![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/DL%20Assignment%202/predicted_cnn.jpg)

# Evaluation
We obtained a prediction accuracy of 0.9975 and a training accuracy of 0.99677