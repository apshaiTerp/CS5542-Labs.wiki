# Lab Assignment 1:

## 1a) - Software Architecture Diagram for Chimpanzee Monitoring Problem in PS1

![System Architecture Model found under Lab1 Folder](https://github.com/apshaiTerp/CS5542-Labs/raw/master/Lab1/SystemArch.png)

## 1b) - Odd Man Out Problem

Pseudocode found [here](https://github.com/apshaiTerp/CS5542-Labs/blob/master/Lab1/doc/OddManOut.java).

### Algorithm Overview

Since we can assume there are two of every element but one in the list, we want to come up with an efficient means to searching our list.  Since we can't avoid scanning every element of the list, We'll choose a linear traversal algorithm to inspect every element of the list.

From there, I use a HashSet to facilitate fast comparison searching.  For each item in our master list, if it does not exist in our HashSet, we add it.  If it does already exist, this means we've found the second entry and can remove it.

Once the full traversal is complete, only one item will remain in the HashSet.

## ZenHub Analytics

### Project Board

You can view the project board [here](https://github.com/apshaiTerp/CS5542-Labs/graphs/commit-activity#boards?repos=79655902).

For this Lab, I created 6 issues (three to represent the first three labs, three for the first three problem sets), created three iterations with a one-week sprint length and terminating on Thursdays.  I then also created two Epics, one to track all Labs, the other to track all Problem Sets.

Image in case link breaks for whatever reason:
![Project Board Image](https://github.com/apshaiTerp/CS5542-Labs/raw/master/Lab1/ProjectBoard.png)

### Burndown Graph

Since I assume this is the analytics requested, you can view the burndown graph for iteration 1 [here](https://github.com/apshaiTerp/CS5542-Labs/graphs/commit-activity#reports?report=burndown&milestoneId=2268810).

Image in case link breaks for whatever reason:
![Burn Down Chart for Iteration 1](https://github.com/apshaiTerp/CS5542-Labs/raw/master/Lab1/BurnDown.png)