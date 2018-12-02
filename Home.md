# PYTHON AND DEEP LEARNING 

## Project Group Number: 6

## Project Title:  Discrimination of benign and malignant mammogram masses.

## Group Members (ID’s):

1.	Pallavi Desai – 6

2.	Harshini Medikonda - 18

3.	Mihir Pitale – 25

# Introduction 

## Motivation:  

Breast cancer in majority of times is determined by Mammography. But this method gives a lot of false positives. So to declare whether the cancer is benign or malignant, Mammography cannot be only factor. Currently doctors are relying on only Mammography and hence gives a lot of false alarms. Here in our proposed project we are taking into considerations like BI-RADS attributes and person’s age to conclude whether the cancer is malignant. 

## Significance :

We are intending to do build a deep learning algorithm that reads the training data to understand the discrimination of benign and malignant cancer outcomes.
The trained data is cross-validated to obtain the accuracy of the built model.New data or test data is given as input to the model. The model classifies whether the result of mammogram is benign or malignant. This could be help doctor make a decision by taking his evaluation into consideration. This improves the chance of detection and reduces the unnecessary biopsies. 

## Objectives:

Objective of this project is to determine whether the cancer is malignant or benign using 6 factors mentioned below There is current method called Mammography which is being currently used to determine Breast cancer. But this technique gives false positives in about 70% of the times. So there is need for system that considers other attributes also to come to conclusion. Hence Objective of this project is to consider following factors and then declare cancer as either benign or malignant. 
1.	BI-RADS assessment: 1 to 5 (ordinal, non-predictive!)
2.	Age: patient's age in years (integer)
3.	Shape: mass shape: round=1 oval=2 lobular=3 irregular=4 (nominal)
4.	Margin: mass margin: circumscribed=1 microlobulated=2 obscured=3 ill-defined=4 spiculated=5 (nominal)
5.	Density: mass density high=1 iso=2 low=3 fat-containing=4 (ordinal)
6.	Severity: benign=0 or malignant=1 (binominal, goal field!)

## System features:

-	Classifies based on millions of similar conditions
-	Larger data set to evaluate all possibilities
-	Predicts the percentage of chance of being malignant.
-	Gives the accuracy of the model itself so that we can go for other opinion too based on its evaluation
-	Can be installed in doctor’s office

# Preparing Data 

### Step 1: Import Dataset file using pandas library 

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/import.PNG)

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/describe0.PNG)


### Step 2: If there is any missing data in file convert it into Nan value.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/nan.PNG)

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/describe0.PNG)

### Step 3 : Avoid Biasing before dropping data 

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/bias.PNG)

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/describe1.PNG)

### Step 4 : Convert data to array

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/features.PNG)

### Step 4 : Normalizing data using preprocessing.StandardScaler()

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/normalisation.PNG)

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/describe1.PNG)

# Approach : Using k-nearest neighbors

* k-nearest neighbors is classification algorithm 
* Since it is classification algorithm, it decides which category the data point belongs to as shown below.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/kmeansDef.PNG)

* The value "k" will determine how many data points around should be considered to make classification as shown in the below image.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/Keffect.PNG)

## Implementation 

* And hence when we building our model we iterated to decide value of K as shown in below snippet

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/kmeanscode.PNG)

* In the loop we are building the model. We are creating KNeighborsClassifier and fitting as shown in below code snippets.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/knnModel.PNG)

* Validation of the model is done using K-fold cross validation

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/valid.PNG)

## Result of RNN

###  For K=1 to K= 15

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/k%3D15.PNG)

### For K= 15 to K=30

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/k%3D30.PNG)

### For K= 31 to K=45

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/k%3D45.PNG)

## Best : K=7
## Accuracy : 0.7940595133145824

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/k%3D7best.PNG)

# Approach : Using Naive Bayes

* This technique is based on Bayes’ Theorem

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/BAyes.PNG)

* According to this algorithm , given a class presence of one particular feature is independent of the other feature
* Using this assumption this classifier classifies a given data point 

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/baiyes2.PNG)

## Implementation

We are creating GaussianNBand() model and fitting it as shown in below code snippets.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/naivemodel.PNG)

* Validation of the model is done using K-fold cross validation

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/valid.PNG)

## Result

## Accuracy : 0.7867865188978912

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/naiveResult.PNG)

# Approach : Using Logistic Regression

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/Logistic1.PNG)

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/Logistic2.PNG)

## Implementation

We are creating LogisticRegression() model and fitting it as shown in below code snippets.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/Logisticmodel.PNG)

* Validation of the model is done using K-fold cross validation

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/valid.PNG)

## Result

## Accuracy : 0.8073583532737221

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/Logisticresult.PNG)

# Approach : Using Random Forest

* Random forest will build multiple decision trees
* These decision trees are them merged to get accurate prediction 
* This technique can both used in classification and regression


![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/Rf.PNG)

## Implementation

We are creating RandomForestClassifier() model and fitting it as shown in below code snippets.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/RFMOdel.PNG)

* Validation of the model is done using K-fold cross validation

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/valid.PNG)

## Result

## Accuracy : 0.7540496480696304

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/RAndomForestResult.PNG)




 






