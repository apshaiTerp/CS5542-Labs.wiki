# Lab Assignment 4:

Main Folder for Project Submission [here](https://github.com/apshaiTerp/CS5542-Labs/tree/master/Lab4).

## Image Processing

For this project, I chose a dataset of images of country flags.  Specifically, the following countries:  Austria, Canada, France, Germany, India, Japan, Mexico, Scotland, the United Kingdom, and the United States.  I spent some time on Google downloading several archtypes of images.  First, I wanted static flat images of the flags with good detail.  Then, I sought out some that were rippled or showing texture or motion.  Finally, I sought out a few images off flags being flown on flagpoles, usually on a blue sky background.  I picked one of each category to use as my test data set.  Some images ultimately had to be removed because they had problems with the image processing code.  This could be used to help with any operation that was required to identify flags, for international settings like parades or conferences or even smaller applications like scanning passports.

The image set wasn't large, with somewhere around 20 - 25 images of each flag.  The patterns are fairly basic in almost all cases, with most flags consisting of a small number of colors in stripes, with very few complicated patterns.  I think this makes edge detection difficult, based on the testing results.  It seemed to be that the more complicated the details on a flag, the easier it was to recognize correctly.

After running my first results, I used the ResizingImage object to create a half-size version as well to duplicate my initial input set.  The two separate runs yielded slightly different results, with more flags being correctly identified, but some of the ones correctly identified in the smaller training data set were then incorrectly identified in the larger training data set.

## Results

### First Run

Here is the resulting match list and Confusion Matrix from the first run, before shrinking and duplicating our training data set.  We recognized 57.7% of our data correctly.

```
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Austria/austria23.jpg
Predicting test image : Austria as Austria
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Austria/austria24.jpg
Predicting test image : Austria as Austria
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Canada/canada1.jpg
Predicting test image : Canada as Canada
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Canada/canada20.jpg
Predicting test image : Canada as Canada
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/France/france20.jpg
Predicting test image : France as Scotland
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/France/france21.jpg
Predicting test image : France as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Germany/germany10.jpg
Predicting test image : Germany as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Germany/germany12.jpg
Predicting test image : Germany as Austria
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/India/india13.jpg
Predicting test image : India as Canada
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/India/india20.jpg
Predicting test image : India as India
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/India/india4.jpg
Predicting test image : India as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Japan/japan16.jpg
Predicting test image : Japan as Mexico
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Japan/japan18.jpg
Predicting test image : Japan as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Japan/japan9.jpg
Predicting test image : Japan as Japan
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Mexico/mexico16.jpg
Predicting test image : Mexico as Mexico
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Mexico/mexico25.jpg
Predicting test image : Mexico as Austria
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Mexico/mexico9.jpg
Predicting test image : Mexico as Japan
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Scotland/scotland11.jpg
Predicting test image : Scotland as Scotland
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Scotland/scotland2.jpg
Predicting test image : Scotland as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Scotland/scotland24.jpg
Predicting test image : Scotland as Scotland
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/UK/uk12.jpg
Predicting test image : UK as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/UK/uk15.jpg
Predicting test image : UK as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/UK/uk2.jpg
Predicting test image : UK as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/United States/us16.jpg
Predicting test image : United States as United States
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/United States/us8.jpg
Predicting test image : United States as Japan
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/United States/us9.jpg
Predicting test image : United States as United States

(9.0,9)
(5.0,9)
(9.0,9)
(8.0,8)
(8.0,8)
(8.0,8)
(7.0,7)
(2.0,7)
(7.0,7)
(5.0,6)
(0.0,6)
(6.0,6)
(5.0,5)
(2.0,5)
(6.0,5)
(8.0,4)
(4.0,4)
(1.0,4)
(0.0,3)
(8.0,3)
(2.0,2)
(7.0,2)
(1.0,1)
(1.0,1)
(0.0,0)
(0.0,0)
0.5769230769230769
 |=================== Confusion matrix ==========================
2.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  2.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  1.0  0.0  0.0  0.0  0.0  1.0  0.0  0.0  
1.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  1.0  0.0  
0.0  1.0  0.0  0.0  1.0  0.0  0.0  0.0  1.0  0.0  
0.0  0.0  1.0  0.0  0.0  1.0  1.0  0.0  0.0  0.0  
1.0  0.0  0.0  0.0  0.0  1.0  1.0  0.0  0.0  0.0  
0.0  0.0  1.0  0.0  0.0  0.0  0.0  2.0  0.0  0.0  
0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  3.0  0.0  
0.0  0.0  0.0  0.0  0.0  1.0  0.0  0.0  0.0  2.0  
0.5769230769230769
```

### Second Run

Here is the resulting match list and Confusion Matrix from the second run, AFTER shrinking and duplicating our training data set.  This time we recognized 65.4%  of our test data correctly, and improvement of 7.7%

```
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Austria/austria23.jpg
Predicting test image : Austria as Mexico
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Austria/austria24.jpg
Predicting test image : Austria as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Canada/canada1.jpg
Predicting test image : Canada as Canada
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Canada/canada20.jpg
Predicting test image : Canada as Canada
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/France/france20.jpg
Predicting test image : France as Japan
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/France/france21.jpg
Predicting test image : France as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Germany/germany10.jpg
Predicting test image : Germany as Austria
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Germany/germany12.jpg
Predicting test image : Germany as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/India/india13.jpg
Predicting test image : India as India
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/India/india20.jpg
Predicting test image : India as India
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/India/india4.jpg
Predicting test image : India as India
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Japan/japan16.jpg
Predicting test image : Japan as Japan
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Japan/japan18.jpg
Predicting test image : Japan as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Japan/japan9.jpg
Predicting test image : Japan as Japan
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Mexico/mexico16.jpg
Predicting test image : Mexico as Austria
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Mexico/mexico25.jpg
Predicting test image : Mexico as Mexico
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Mexico/mexico9.jpg
Predicting test image : Mexico as Mexico
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Scotland/scotland11.jpg
Predicting test image : Scotland as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Scotland/scotland2.jpg
Predicting test image : Scotland as Scotland
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/Scotland/scotland24.jpg
Predicting test image : Scotland as France
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/UK/uk12.jpg
Predicting test image : UK as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/UK/uk15.jpg
Predicting test image : UK as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/UK/uk2.jpg
Predicting test image : UK as UK
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/United States/us16.jpg
Predicting test image : United States as United States
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/United States/us8.jpg
Predicting test image : United States as United States
file:/C:/Users/ac010168/workspaces/umkc/Lab4Images/data/testflags/United States/us9.jpg
Predicting test image : United States as United States

(9.0,9)
(9.0,9)
(9.0,9)
(8.0,8)
(8.0,8)
(8.0,8)
(2.0,7)
(7.0,7)
(8.0,7)
(6.0,6)
(6.0,6)
(0.0,6)
(5.0,5)
(2.0,5)
(5.0,5)
(4.0,4)
(4.0,4)
(4.0,4)
(2.0,3)
(0.0,3)
(2.0,2)
(5.0,2)
(1.0,1)
(1.0,1)
(2.0,0)
(6.0,0)
0.6538461538461539
 |=================== Confusion matrix ==========================
0.0  0.0  1.0  0.0  0.0  0.0  1.0  0.0  0.0  0.0  
0.0  2.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  1.0  0.0  0.0  1.0  0.0  0.0  0.0  0.0  
1.0  0.0  1.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  0.0  0.0  3.0  0.0  0.0  0.0  0.0  0.0  
0.0  0.0  1.0  0.0  0.0  2.0  0.0  0.0  0.0  0.0  
1.0  0.0  0.0  0.0  0.0  0.0  2.0  0.0  0.0  0.0  
0.0  0.0  1.0  0.0  0.0  0.0  0.0  1.0  1.0  0.0  
0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  3.0  0.0  
0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  0.0  3.0  
0.6538461538461539

Process finished with exit code 0
```

### Conclusions

Improving the dataset did increase accuracy.   I believe with a larger data set, we'd be able to more accurately predict the correct flag.  I was surprised that adding more data made some previously accurate tests no longer be recognized, even though it improved the overall accuracy.  I also found it interesting that flags with relatively few details were much harder to be recognized.  Without a large number of data points to compare, it makes correct analysis difficult.