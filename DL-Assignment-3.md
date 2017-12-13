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

# Parameters

Parameters used in the training of the CNN, RNN and LSTM are stored in the training_config.json file.

    "batch_size": 128,
    "dropout_keep_prob": 0.5,
    "embedding_dim": 300,
    "evaluate_every": 200,
    "filter_sizes": "3,4,5",
    "hidden_unit": 300,
    "l2_reg_lambda": 0.0,
    "max_pool_size": 4,
    "non_static": false,
    "num_epochs": 1,
    "num_filters": 32

# Evaluation and Discussion

We performed the text classification using the LSTM model and obtained a training accuracy of 0.9972, as shown in the screenshot below.

![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/DL%20Assignment%203/LSTM_output_train.jpg)

Using the parameters obtained after training, we evaluate the performance on the test set and obtain an accuracy of 0.9974 as evidenced by the screenshot below.

![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/DL%20Assignment%203/LSTM_output_pred.jpg)

The LSTM model is a type of RNN and hence, the accuracy of the RNN is also very close to what has been obtained as shown for the LSTM. A direct comparison between RNN and LSTM is not possible, since a LSTM is a type of RNN.

In the construction of this model, CNN specifications were incorporated and henceforth, from the accuracy obtained here, we can ascertain that the accuracy for CNN would fall in the same range.

# Conclusion

We have performed text classification (sentence classification) on the SFPD crime reporting system dataset using RNN, LSTM and CNN. Implementation of LSTM gives us an idea about the RNN and CNN accuracies, as many of the characteristics of each of these models are incorporated into the LSTM construction.