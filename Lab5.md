# Lab Assignment 5:

Main Folder for Project Submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab5).

# Overview

This Lab Submission consists of 5 separate components, though two share the same project:
* Scala Image Processing Model Generator
* Unfiltered Scala Server
* HTML5 Website that interacts with the Unfiltered Server
* Conversations API library via API.AI
* Java REST Service call to provide a webhook to API.AI

## Scala Image Processing Model Generator

For the image processing, I choose to experiment for our Group Project.  I took a 360-degree image of my gameroom at home, and used that as the basis for comparison.  I then took individual video of 9 different elements in the game room, and used VLC to capture frames to form my training data set.  In total, 241 images were used to form the training set, though thousands are available.  My Scala instance keeps generating fatal errors (Virtual Function Call issues) that prevent me from using my full data set.

For our team project, I wrote an Android application that captured Screenshots from the VR viewer to eventually submit for comparison.  To build the test data set, I sampled a couple of images from each category that were not used in the training data set, then included several focused screenshots taken through the Android app.

Several of these images are featured on the web page that I will touch on below.

###  Confusion Matrix and Analysis

The full results are stored [here](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab5/doc/Lab5TrainingResults.txt)
```
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/bookcase/book_00284.jpeg
Predicting test image : bookcase as bookcase
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/bookcase/book_00652.jpeg
Predicting test image : bookcase as bookcase
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/dc/dc_00008.jpeg
Predicting test image : dc as dc
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/dc/dc_00343.jpeg
Predicting test image : dc as dc
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/firefly/firefly_00009.jpeg
Predicting test image : firefly as firefly
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/firefly/firefly_00318.jpeg
Predicting test image : firefly as firefly
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/lotr/lotr_00084.jpeg
Predicting test image : lotr as lotr
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/lotr/lotr_00296.jpeg
Predicting test image : lotr as lotr
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/lotr/lotr_00416.jpeg
Predicting test image : lotr as lotr
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/lotr/lotr_00639.jpeg
Predicting test image : lotr as lotr
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/shelf/shelf_00143.jpeg
Predicting test image : shelf as shelf
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/shelf/shelf_00620.jpeg
Predicting test image : shelf as shelf
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/starwars/sw_00035.jpeg
Predicting test image : starwars as starwars
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/starwars/sw_00303.jpeg
Predicting test image : starwars as starwars
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/starwars/sw_00604.jpeg
Predicting test image : starwars as starwars
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/starwars/sw_00983.jpeg
Predicting test image : starwars as starwars
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/table/table_00071.jpeg
Predicting test image : table as table
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/table/table_00289.jpeg
Predicting test image : table as table
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/table/table_00838.jpeg
Predicting test image : table as bookcase
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/table/table_00969.jpeg
Predicting test image : table as bookcase
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/weapon/weapon_00009.jpeg
Predicting test image : weapon as weapon
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/weapon/weapon_00522.jpeg
Predicting test image : weapon as weapon
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/who/who_00072.jpeg
Predicting test image : who as who
file:/C:/Users/ac010168/workspaces/umkc/Lab5Images/data/test/who/who_00689.jpeg
Predicting test image : who as who
 |=================== Confusion matrix ==========================
2.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  2.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  2.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  0.0  4.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  0.0  0.0  2.0  0.0  0.0  0.0  0.0  
0.0  0.0  0.0  0.0  0.0  4.0  0.0  0.0  0.0  
2.0  0.0  0.0  0.0  0.0  0.0  2.0  0.0  0.0  
0.0  0.0  0.0  0.0  0.0  0.0  0.0  2.0  0.0  
0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  2.0  
0.9166666666666666
```

## Unfiltered Scala Server

The Unfiltered Server is included under the Lab5Images project.  It's basically a near image of the version distributed in class.  I did try deploying it to heroku, but I could not get it to respond to requests once deployed.

## HTML5 Website that interacts with the Unfiltered Server

I wrote a simple site using Bootstrap and featuring the Google VR View object to show the 360 degree space the images were taken from.  I then post one snapshot image taken from our Android application, and invite the user to submit a request to identify the image.

![Screen Cap Also Found in doc folder](https://raw.githubusercontent.com/apshaiTerp/CS5542-Labs/master/Lab5/doc/site-screencap.png)

## Conversations API library via API.AI

This was a fairly straight forward implementation.  I implemented a Welcome Intent with several options to engage the conversation, then two intents.  The first responded to questions about the video, which came from the movie Jurassic World.  The second intent provides the description of the keywords found from Clarifai.  I implement the webhook service to fetch the keywords.

An export of the project is included in the src directory for Lab5.

## Java REST Service call to provide a webhook to API.AI

This was a simple REST service implemented in Eclipse.  It supports a GET and POST method, which in this case basically serve up the same content.  I didn't think it was necessary to add a third layer of abstraction to create a remote database somewhere to store the simple answer.

The heroku URL is [here](https://lab5webhook.herokuapp.com/webhook).

The Response returned looks like this:

```
{"displayText":"This video features the following elements: people, adult, man, portrait, one, indoors, urban, boy, wear, business","speech":"This video features the following elements: people, adult, man, portrait, one, indoors, urban, boy, wear, business","source":"Lab5 Rest Service"}
```



