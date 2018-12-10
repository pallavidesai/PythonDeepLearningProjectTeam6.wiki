# PYTHON AND DEEP LEARNING 

## Project Group Number: 6

## Project Title:  Discrimination of benign and malignant mammogram masses.

## Group Members (ID’s):

1.	Pallavi Desai – 6

2.	Harshini Medikonda - 18

3.	Mihir Pitale – 25

# Introduction 

## Objectives:

Objective of this project is to determine whether the cancer is malignant or benign using 6 factors mentioned below There is current method called Mammography which is being currently used to determine Breast cancer. But this technique gives false positives in about 70% of the times. So there is need for system that considers other attributes also to come to conclusion. Hence Objective of this project is to consider following factors and then declare cancer as either benign or malignant. 
1.	BI-RADS assessment: 1 to 5 (ordinal, non-predictive!)
2.	Age: patient's age in years (integer)
3.	Shape: mass shape: round=1 oval=2 lobular=3 irregular=4 (nominal)
4.	Margin: mass margin: circumscribed=1 microlobulated=2 obscured=3 ill-defined=4 spiculated=5 (nominal)
5.	Density: mass density high=1 iso=2 low=3 fat-containing=4 (ordinal)
6.	Severity: benign=0 or malignant=1 (binominal, goal field!)

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/mammography1.PNG)

## Motivation:  

Breast cancer in majority of times is determined by Mammography. But this method gives a lot of false positives. So to declare whether the cancer is benign or malignant, Mammography cannot be only factor. Currently doctors are relying on only Mammography and hence gives a lot of false alarms. Here in our proposed project we are taking into considerations like BI-RADS attributes and person’s age to conclude whether the cancer is malignant. 

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/mammography.PNG)

## Significance :

We are intending to do build a deep learning algorithm that reads the training data to understand the discrimination of benign and malignant cancer outcomes.
The trained data is cross-validated to obtain the accuracy of the built model.New data or test data is given as input to the model. The model classifies whether the result of mammogram is benign or malignant. This could be help doctor make a decision by taking his evaluation into consideration. This improves the chance of detection and reduces the unnecessary biopsies. 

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

# Approach : Using Decision Tree
* Decision tree is the most ground-breaking and prevalent device for classification and prediction methodology. A 
  Decision tree is a flowchart like tree structure, where each inner node means a test on a trait, each branch 
  speaks to a result of the test, and each leaf node (terminal node) holds a class name 
* It classifies and goes down in a hierarchical manner from root node to the leaf node
* Whole process is done to classify the given instance.
* Decision Tree can handle both continuous and categorical variable without much of computation process

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/Decisiontree.gif)

* A minute disadvantage of this decision tree is that Decision-tree learners can create over-complex trees that do not generalize the data well. This is called overfitting. Also small change in the data can cause a completely different tree being produced which is called as variance.

## Implementation
* Firstly, we input the data set from .csv and specify the missing values of “?” so that they won’t be a problem, thereby refining our dataset in to number of rows and columns without missing values.
* Some data was missing, so we made sure we had to drop the missing data values and describe the data as whole number.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/DT1.PNG)

* Features, classes and names of the data sets are defined. Additionally, we scale and fit the data through standard scaler.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/DT2.PNG)

* Decision tree does the train_test_split at first and then have the decision tree classifier to merge the data and fit it through training input to print the output accuracy.
* Validation of model is done using K-fold validation.
![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/DT3.PNG)

## Result

## Accuracy from the decision tree is 0.7355769230769231
## Accuracy from K-fold validation is 0.7373557945552291

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/DTOutput.JPG)

# Approach : Using Linear SVM

* Linear Support Vector machine is advanced way of clustering the data and divides the data into best fit linear hyperplane.
* The svm.svc splits the data in to clusters and uses different kernel tricks to test it
* It is a supervised learning techinique
* Linear Kernel: K(X,Y)=XTY

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/pPraK.png)

## Implementation

* After normalizing the data using preprocessing.Standard scaler which is common in our case for all models, we apply linear SVM by specifying the kernel and C value which is default set to 1.
* C value is basically error penalty term, how nicely you want to classify the data appropriately.
* Then , model is fitted and predicted accordingly with the desired accuracy as the output.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/LineraSVM.PNG)

## Result
## Accuracy from the LinearSVM is 0.769230769230793
## Accuracy from 10-fold validation is 0.7964988884352

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/linearsvmoutput.JPG)

## Approach: Using Poly SVM

* Poly Support Vector machine is advanced way of clustering the data and divides the data into best fit non-linear hyperplane.
* Degree value is used which tries to fit data best to the existing plane
* The svm.svc splits the data in to clusters and uses different kernel tricks to test it
* It is a supervised learning techinique
* Polynomial kernel: K(X,Y)=(γ⋅XTY+r)d,γ>0
* Here rr, dd, and γγ are kernel parameters

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/poly.png)

## Implementation

* After normalizing the data using preprocessing.Standard scaler which is common in our case for all models, we apply poly SVM by specifying the kernel and C value which is default set to 1.
* C value is basically error penalty term, how nicely you want to classify the data appropriately.
* Degree parameter is passed for degree of svc class which is basically degree of the polynomial.
* Then, model is fitted and predicted accordingly with the desired accuracy as the output.

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/PolySVM.PNG)

## Result
## Accuracy from the Poly SVM is 0.75
## Accuracy from 10-fold validation is 0.7927753932599667

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/polysvmoutput.JPG)

## Approach: Using rbf SVM

* RBF uses normal curves around the data points, and sums these so that the decision boundary can be defined by a type of topology condition such as curves where the sum is above a value of 0.5. 
* Gamma value is used which tries to fit data best to the existing plane
* The svm.svc splits the data in to clusters and uses different kernel tricks to test it
* It is a supervised learning techinique
* Radial basis function (RBF) 
* Kernel: K(X,Y)=exp(∥X−Y∥2/2σ2)K(X,Y)=exp⁡(‖X−Y‖2/2σ2) which in simple form can be written as exp(−γ⋅∥X−Y∥2),γ>0exp⁡(−γ⋅‖X−Y‖2),γ>0

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/svc_parameters_using_rbf_kernel_15_0.png)

## Implementation

* After normalizing the data using preprocessing.Standard scaler which is common in our case for all models, we apply rbf SVM by specifying the kernel and C value which is default set to 1.
* C value is basically error penalty term, how nicely you want to classify the data appropriately.
* Then, model is fitted and predicted accordingly with the desired accuracy as the output

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/rbfsvm.PNG)

## Result

## Accuracy from the RBFSVM is 0.77887665364384634
## Accuracy from 10-fold validation is 0.8048454945363

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/rbfsvm.PNG)

## Approach: Using Sigmoid SVM

* Sigmoid Support Vector machine is advanced way of clustering the data and returns the value of either 0 or 1 as the output of accuracy.
* It is a non-PSD kernel
* Gamma value is used which tries to fit data best to the existing plane
* The svm.svc splits the data in to clusters and uses different kernel tricks to test it
* It is a supervised learning techinique
* Sigmoid Kernel: K(X,Y)=tanh(γ⋅XTY+r)K(X,Y)=tanh⁡(γ⋅XTY+r) which is similar to the sigmoid function in logistic regression
* Here rr, dd, and γγ are kernel parameters

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/nonsep_svm_sigmoid.png)

## Implementation

* After normalizing the data using preprocessing.Standard scaler which is common in our case for all models, we apply sigmoid SVM by specifying the kernel and C value which is default set to 1.
* C value is basically error penalty term, how nicely you want to classify the data appropriately.
* Then, model is fitted and predicted accordingly with the desired accuracy as the output.


![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/sigmoidsvm.PNG)

## Result

## Accuracy from the Sigmoid SVM is 0.701975445757
## Accuracy from 10-fold validation is 0.7351976785865

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/sigmoidoutput.JPG)

## Neural Network 

* After doing all models we came to implement our model using neural network 

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/neural_network.PNG)

* We created 2 hidden layers
* 1 input layer and 1 output layer 

## Implementation

* We created a model and added hidden layers that is shown in below code snippet 

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/model.PNG)

## Results 

## Accuracy : 0.8060240973909216

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/neuralNetwork.PNG) 

## Final Model

* Takes input from user and gives us whether cancer is benign or malignant 

![](https://github.com/pallavidesai/PythonDeepLearningProjectTeam6/blob/master/document/result.PNG)

## Conclusion

* We hereby came with a general and productive conclusion by implementing neural networks classification models and implementing it on the data set, thereby training and testing our model to find out whether the tumor is Malignant or benign.
* Analysis was done using k-fold validation for accuracy purposes.
* This structure is easy to deploy in doctor's office and would save additional cost and time required to put in for testing purposes in order to identify if the tumor is benign or malignant.
* Also, It can be further modified in terms of parameters by adding them, in our case we used age, intensity, shape.
* This project can also be deployed on a website and hosted virtually thereby providing ease of usage because of its easy to understand interface.

References 

* http://archive.ics.uci.edu/ml/datasets/mammographic+mass
* https://ieeexplore.ieee.org/document/8105545
* https://www.kaggle.com/overratedgman/mammographic-mass-data-set/kernels
* https://medium.com/@ericscuccimarra/convnets-for-classifying-ddsm-mammograms-1739e0fe8028
* https://www.youtube.com/watch?v=yftN1D6KrEk




















































