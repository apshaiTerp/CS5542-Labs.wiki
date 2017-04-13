# Lab Assignment 11

Main folder for project submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab11).

# Overview

This lab consists once again of two portions.  The first is a further adaptation of the Inception Model from Lab10, paired with a LTSM neural network that generates captions based on items detected by the Inception model.  The second portion of the lab is yet another continuation of the Google Conversation API.

## Tensorflow Multi-Stage System

The task was to adapt this model to use new images, then generate captions, albeit rough ones.  We were told in class that we have to just use the model provided, since it would take FAR too long to actually retrain the model on our own.  Based on my experience last Lab, which I didn't fully complete, I knew the Inception model was a poor choice for my project data set.  That being said, I did make an attempt this time around to figure out how to get the code to work.

The sample code this one took all the complexity of the last lab and cranked it up to 11.  There's way too much going on in this sample code to really figure out where to change what.  I added my dataset, tried tweaking things here and there, and ultimately was unable to adapt the model successfully.  I've included the code I have, but it's not functional in the committed state, and many of the important files are too large to check in to GitHub, so I'm not sure what you were even expecting from this lab.

## Conversation API

This part of the project involves using the Conversation API to once again do something pointless, since its entirely impractical to apply this particular API to this project.  For our team project, I focused on the back-end systems, and my partner has been handling the Conversation API elements of our project.  As such, I did not chose to work on this aspect for this Lab. 

## Editorial

As this is the last lab, I just want to say this may be the worst one yet.  While the tensorflow portion is probably the most interesting piece because it supposedly is trying to put together several of the things we've learned to see them work.  In reality, it's like trying to perform an appendectomy blindfolded.  The code was far too complex to jump into without far more extensive instruction than we received (I do not mean this as a knock on Mani, I think it was one of the better Lab presentations we had).  There were too many moving pieces to explain any of them, and I take no satisfaction from just changing a circle to a square and watching how a result changes.

I also continue to remain frustrated with the insistence on using the Conversation API.  It feels entirely shoehorned in, has nothing to do with developing a deep learning application, and just feels like a requirement that was added because it seems cool.

I feel relieved to be done with these labs.  Of the 11 we've done, I think I got real value out of maybe 4.