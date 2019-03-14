
## TEAM DETAILS:
**1. NAME**: Aashish Thota

   **CLASS ID:** 37

   **TEAM NUMBER:** 9

**2. NAME**: Nikhil Shravan Krishna Sanka

   **CLASS ID**: 34

   **TEAM NUMBER**: 9

**3. NAME:** Sri Venkat Sumanth Sanakkayala

   **CLASS ID**: 33

   **TEAM NUMBER** : 9

**OBJECTIVE**:

***


The main objective of this lab assignment is to get hands on Machine Learning techniques and also on natural language processing techniques.

**1) Different Learning Algorithm** :

***

**Objective** :  To perform Exploratory Data Analysis and apply three different Learning Algorithms and test the score.

**Approach** : 

***

* Removed null values from dataset
* Converted categorical variables to numerical format
* checked for correlation between features and output
* removed unnecessary attributes
* applied naive bayes, Support vector classifier and KNN classifier
* calculated the scores

**CODE** : 

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2ci.PNG?raw=true)

**OUTPUT** : 

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2i.PNG?raw=true)

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/Screenshot%20(133).png?raw=true)

**2) K Means Cluster Visualization and elbow curve** : 

***

**Objective** : Apply K means cluster on dataset and visualize elbow curve and find silhouette score .

**Approach** : 

***

* Took a empty array, andran a for loop for k=1 to k=15
* for each k value fit a k means alogorithm and find the inertia i.e the variance or distance between points in a cluster
* add the inertia to the array
* lastly fit a plot with x-axis as k values and y-axis as sum of squared error
* select the k value which has least error
* Visualized the clusters using matlab scatter plot 

**CODE** : 

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2ciib.PNG?raw=true)

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2cii.PNG?raw=true)
**OUTPUT**:

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2i.PNG?raw=true)

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/Screenshot%20(134).png?raw=true)

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/Screenshot%20(135).png?raw=true)

**3) Natural Language processing on a input file ** :  

*** 

**Objective** : Read the input file perform text analysis.

**Approach** : 

***

* Read the text file
* Divide into tokens
* perform lemmatization technique 
* Then get trigrams store in a array
* get most common top 10 trigrams
* find sentences with those trigrams and concatenate them 

**Code** :

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2ciii.PNG?raw=true)

**Output** :

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2iii.PNG?raw=true)

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2iiib.PNG?raw=true)

**4) Multiple Regression** :
 
***

**Objective** : Apply multiple Regression on data set and then perform EDA and test for the RMSE score and R2 score. 

**Approach** : 

***

* Perform multiple regression
* Divide data set into training and testing data
* Remove null values from the data
* perform correlation operation
* remove attributes with less correlation
* apply multiple regression operation
* perform rmse and r2 score before and after EDA

**Code**: 

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2civ.PNG?raw=true)

**Output**:

![](https://github.com/Nikhilkrishnas/pythonlab/blob/master/lab2/screenshots/lab2iv.PNG?raw=true)

**VIDEO LINK:**

***

[Youtube LInk](https://youtu.be/uyJuSVWGCkc)

**GitHub Code**: 

***
[Code](https://github.com/Nikhilkrishnas/pythonlab/tree/master/lab2/code/lab2)
