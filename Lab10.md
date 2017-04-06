# Lab Assignment 10

Main folder for project submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab10).

# Overview

This lab consists of two portions.  The first is an adaptation of the Inception model in Tensorflow to retrain an existing model to fine tune the analysis of some image dataset in a short amount of time.  The second portion is a continuation of the Google Conversation API through API.AI, and using that service to route requests to a web service.

## Tensorflow Inception Model

The task was to adapt the code to train new images.  I spent some time on this, but ultimately did not complete this effort because I would rather make progress on the main project which is already highly accurate, and for which the provided Inception model is actually a very poor fit.

As a result, I am not submitting code for this portion of the project, though I will say that the accuracy, even when providing a large training data set (the same one I used for Lab 9 and my project) still did not yield very accurate results at all, peaking at just over 50%.

## Conversation API

This part of the project involves using the Conversation API to connect to developed web services.  For our team project, I focused on the back-end systems, and my partner has been handling the Conversation API elements of our project.  As such, I did not chose to work on this aspect for this Lab. 

## Editorial

The more we do explore the Conversation API, the more I believe that requirement for our project is awkwardly shoehorned in.  It does not naturally fit the project we are trying to work on, and the API is clumsy enough that is makes for a very poor middle man.  The problem isn't really just question and answer, it's a question about a specific piece of data, and the API is not suited for passing along 'passenger' data through it to other more meaningful services.  Hopefully my partner is able to make meaningful progress with it, because I believe more meaningful application functionality would be better facilitated via pre-scripted audio cues trigger by directly invoking our web services than by running through Google's Conversation API.