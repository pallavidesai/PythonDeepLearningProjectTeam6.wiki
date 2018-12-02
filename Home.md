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




 






