# Lab Assignment 9

Main folder for project submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab9).

# Overview

This lab consists of two portions.  The first is an introduction to CNN modeling in Tensorflow, which was adapted to use a dataset designed for this project.  The second portion of this project was an extension of the previous work done for the Conversation API using API.AI.

## Tensorflow

Our task was to adapt the tensorflow workflow designed in Lab8 to use a dataset related to our project, and change the processing approach from Softmax to CNN.  To accomplish this task, I built a dataset for our project that consists of 9 classifiers with 150 training images of size 400 x 400 per classifier, and 10 test images also of size 400 x 400 per classifier which are not part of the training data set.

A link to the dataset can be found [here](https://github.com/apshaiTerp/CS5542-Labs/blob/master/Lab9/doc/dataset3.zip).

In adapting the softmax approach to a CNN, we needed to make some changes and tweak some parameters as set from the MNIST dataset.  Instead of 28 x 28 pixel images, 400 x 400 proved to be too large, so we had to resample the image down to 200 x 200.  This means that our tensor dimension had to change from 784 to 40000, and our classifier tensor size from 10 to 9.  This also means that our pooling layers which have the effect of reducing the image size by 4 in each dimension, we had to change those tensor sizes from multiples of 3136 (7 * 7 * 64) to 160000 (50 x 50 x 64).

For the version used in this lab, I performed 100 iterations, with a sample size of 10% (135 images) per iteration.  This resulted in generating a model with 98.7% accuracy for our test data set.

### Tensorboard Graphs

I'm not sure what I did differently, but there weren't as many possible graphs visible through the Tensorboard interactive panel.  Here are the graphs that were made available:

* Tensorflow Graph
![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab9/doc/graph-run.png)

* Cross Entropy Graph
![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/cross_entropy.jpg)

* Cross History Graph1
![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/cross_hist.jpg)

* Cross History Graph2
![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/cross_hist2.jpg)

## Visual Questioning and Answering System

This part of the project involves using the Conversation API to connect to our existing services for Spark and Clarifai.  For our team project, I focused on the back-end systems, and my partner has been handling the Conversation API elements of our project.  As such, I did not chose to work on this aspect for this Lab. 