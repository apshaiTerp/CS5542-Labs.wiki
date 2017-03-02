# Lab Assignment 6

Main folder for project submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab6).

# Overview

This lab submission contains three elements:
* Libraries to perform fuzzy image analysis using a Decision Tree Model
* Libraries to perform fuzzy image analysis using a Random Forest Model
* Android Application to process images against Clarifai and Spark Server

Both Analysis models are exposed via a REST Service written in Spark as well.

##  Fuzzy Image Analysis

Once again, I used a clip from the movie Jurassic World as my video reference.  I tried to have the video focus on three elements:  A Velociraptor, Chris Pratt, and his coworker.  After training the image, the two approaches yielded the following Confusion Matrices for the test data:
```
Random Forest Results:
Accuracy:0.3333333333333333
Confusion Matrix:
0.0  1.0  0.0  
0.0  0.0  1.0  
0.0  0.0  1.0  

Decision Tree Results:
Accuracy:0.6666666666666666
Confusion Matrix:
0.0  1.0  0.0  
0.0  1.0  0.0  
0.0  0.0  1.0  
```

## Rest Service Results

The Spark REST Service returns results in the following format when searching for the Chris Pratt image:

```
Decision Tree gave me the result of Chris Pratt
Random Forest gave me the result of Chris Pratt
```

## Android Application

I was not able to complete the Android App before the deadline.  It was complete, but I experienced a BSOD, and my Android project became corrupted.  I restored as much as I could in the time I had left, but it does not reflect the REST calls it was previously making.

Included here is a screen shot of the application as running on the last stable build pre-BSOD from my phone:
![Android Phone Screen from doc](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab6/doc/Screenshot_20170301-235559.png)
