# Lab Assignment 2:

Main Folder for Project Submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab2).

## 1) - Spark Programming

### Algorithm Overview

For this project, I chose to expand on the WordCount problem.  For source material, I gathered the contents from the [Wheel of Time entry in Wikipedia](https://en.wikipedia.org/wiki/The_Wheel_of_Time) to use as my input data.

In addition to the standard WordCount steps, I added in a UDF designed to help normalize the data.  Specifically, during the mapping stage, we apply this UDF to each word key, converting the text to lower case and stripping almost all non-alphanumeric characters.

Once the WordCount process has been reduced, I apply a count() to report how many unique words were found.  Following the count, I sort the results by the wordcount in descending order, then take the top 25 results.

### Functions used

This lab requires the use of at least two transformations and two actions.  Summarized here are the actions I used:
* flatMap()
* map()
* sanitizeWord() (UDF mentioned above)
* reduceByKey()
* count()
* sortBy()
* take()

### Execution Results

The full sorted results can be found [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab2/SparkTutorial2/wotoutput).

Here is the main output after we cut to the top 25 Results:

```
There were 1736 total unique words found
The Top 25 Search Terms in the Wheel of Time wiki page
the  :  474
of  :  251
and  :  148
to  :  124
in  :  117
a  :  110
as  :  59
  :  58
that  :  44
was  :  43
one  :  42
time  :  40
by  :  40
with  :  38
for  :  37
on  :  36
are  :  34
power  :  34
is  :  31
world  :  29
their  :  29
series  :  29
wheel  :  29
be  :  27
from  :  25
```

## Spark MapReduce Flow Diagram

![Spark MapReduce Diagram](https://github.com/apshaiTerp/CS5542-Labs/raw/master/Lab2/Spark%20Diagram.png)

Click [here](https://github.com/apshaiTerp/CS5542-Labs/raw/master/Lab2/Spark%20Diagram.png) for full-size image.