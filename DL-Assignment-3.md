# Introduction

We perform text classification with CNN, RNN and LSTM on a single dataset to compare the accuracy of the methods.

# Objectives

• To perform text classification with CNN
• To perform text classification with RNN
• To perform text classification with LSTM
• Compare the accuracy of the 3 methods

# Approaches/Methods

A text classification (sentence classification to be exact) has been performed in this project, where the samples of the dataset have been classified into 39 classes. The model was constructed using CNN, RNN and LSTM on TensorFlow.

# Workflow

The dataset is split into a training and test set. During training, the accuracy is calculated at periodic intervals and once the training session ends, a set of parameters are obtained. With the trained parameters, the model is applied to the test set. The accuracy on the test set is further calculated.

# Dataset

The dataset is obtained from SFPD Crime Incident Reporting system. Data used is from 1/1/2003 to 5/13/2015. A sample of the dataset is given below.

![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/DL%20Assignment%203/Dataset_sample.jpg)
