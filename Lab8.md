# Lab Assignment 8

Main folder for project submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab8).

# Overview

This lab consists of two portions.  The first is an introduction to softmax in Tensorflow, which involved both learning more of the techniques behind Tensorflow as well as a better grasp of python.  The second part is a VR application written for Android using the Google Cardboard API.

## TensorFlow

The task for this assignment was to implement a softmax regression approach on a dataset other than the MNIST as presented in the lab.  This posed several challenges.  First, significant portions of the code used in the tutorial was code only written for the tutorial and only for MNIST.  Using any other dataset means you throw out not only the data load portion of the project, but also the core data structure that stored the list and how the data was sampled in each iteration.

For my implementation, I chose the CalTech-101 image dataset, which consists of ~8700 images across 101 categories.  While I could get my application to load and process all 8700 images, I kept getting errors while trying to run softmax.  In the end, I had to reduce the dataset size down to 47 classes and ~3700 images.  The algorithm for loading the content from the raw images, generating the file labels, and sampling the data set all had to be written from scratch.  I didn't know any python two weeks ago, so half of the challenge with this project was learning to perform basic operations in python, then massaging the data into the correct format needed for tensorflow.

My training harness performs 200 iterations, and takes about 30 minutes to complete, though most of that time is spent reading in the image data and generating the model.  If I could figure out how to pre-process the data (like the MNIST data set is), I'm sure I could get much better performance out of this task.

### TensorBoard Graphs

For some reason, not all of my graphs came out when I launched Tensorboard, so here is a selection of those that did:

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/bias.jpg)

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/bias2.jpg)

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/cross_hist.jpg)

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/graphs.jpg)

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/max_weight.jpg)

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/weights.jpg)

# Google Cardboard Application

For our first project iteration, I already implemented a Cardboard app showing a panorama view of my game room.  In addition to simply rendering the panorama view, our app also creates screencaps of the current center of frame when the trigger is pressed.  Included below are artifacts that demonstrate the capabilities of the application:

## The Raw Panorama Image

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/gameroomhalfsplit.jpg)

## Screen Shot of the Cardboard App Running

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/Screenshot_20170217-111935.png)

## Series of Screenshots taken by the application

![](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab8/doc/screenshots.JPG)

Further documentation can be found here:

[Project Iteration 1 Report](https://github.com/billjcapps/VRScavengerHunt)

