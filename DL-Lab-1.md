## The coding is adapted from http://web.stanford.edu/class/cs20si/lectures/notes_03.pdf

Before the logistic regression classifier is implemented, the MNIST dataset is downloaded. This dataset consists of handwritten digits for classification and is already preprocessed. It is divided into 55000 training points, 5000 validation points and 10000 test points. There are 10 rows of images in the dataset, from 0-9, with corresponding class labels. Each image is 28x28 pixels and is stored as a 1x784 1-D tensor. Using one-hot encoding, the output label is represented as a 1x10 tensor, where if the predicted class is ‘1’, then the element in the second index will be 1, if predicted class is 2, then the third index will have a ‘1’ and so on. The output tensor and the true class labels are compared to see if the classification has been correctly performed.

Due to the large size of the training, validation and test sets, the logistic regression classifier is trained using small batches of the data. In TensorFlow, all the variables, parameters and operations are defined beforehand. Using the ‘tf.session()’ command, the logistic regression classifier is trained. With successive iterations, the parameters for the classifier, the weight and the bias, are updated and the accuracy of prediction calculated.

The graphical procedure of TensorFlow is visualized using TensorBoard.

# Workflow

The workflow followed to create the logistic regression classifier is outlined in the following steps.

Step 1: Read in the MNIST dataset

Step 2: Define parameters for the model

Step 3: Create placeholders for features, ‘X’, and labels, ‘Y’

Step 4: Create weights and bias, ‘w’ and ‘b’, for the logistic regression classifier

Step 5: Predict ‘Y’ from ‘X’ and ‘w’, ‘b’

Step 6: Define loss function

Step 7: Define training optimizer

Step 8: Train and test the model

The TensorFlow workflow is captured using TensorBoard and is given below:

![](https://github.com/wafidanesh/CS5590Fall2017/blob/master/DL%20Lab%201/TensorBoard.png)