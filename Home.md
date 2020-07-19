Welcome to the Data-Science-Project wiki!
# Data Science Team Project
This project made in Data Science class.
This program code based on python

***


# Project Explain  
Analyze the relationship of tendency and discover the crime pattern in New Orleans Police Report

***

## 1. Objective Setting
* Analyze the relationship of what component relates
* Analyze the tendency and discovers the crime pattern.
![image](https://user-images.githubusercontent.com/44600628/87881022-667e8f80-ca31-11ea-9347-f2c3490ccb76.png)


## 2. Data Curation
* Rate : 2018.01.01~2018.12.313
* Row : 122.536
* Column : 21

https://www.kaggle.com/ericgoldberg/safety-and-crime-911-calls-new-orleans-2018

## 3. Data Inspection
> 1) Suitability Check (Diagram)
![image](https://user-images.githubusercontent.com/44600628/87881062-ae051b80-ca31-11ea-8d42-86007ba0e9fb.png)

> 2) Data Quality

![image](https://user-images.githubusercontent.com/44600628/87881192-98dcbc80-ca32-11ea-8c14-1fb48074e407.png)


![image](https://user-images.githubusercontent.com/44600628/87881188-8cf0fa80-ca32-11ea-9ffa-358f6dfe9c39.png)

## 4. Data Preprocessing
> 1) Data Value Changes -  Clearing dirty data
- Missing Data

Victim Number, Offender Number = NULL ==> Mode

Victim Info, Offender Info = NULL ==> Drop

- Wrong Data

Victim Age, Offender Age <0, >100 ==> Mean

Data Discretization

![image](https://user-images.githubusercontent.com/44600628/87881501-94190800-ca34-11ea-8ebf-aff9283a4279.png)


> 2) Feature Engineering -  Feature Creation

![image](https://user-images.githubusercontent.com/44600628/87881401-02a99600-ca34-11ea-9652-56b863940b63.png)

![image](https://user-images.githubusercontent.com/44600628/87881405-0e955800-ca34-11ea-9140-13bb5153887d.png)

## 5. Data Analysis
* Decision Tree

![image](https://user-images.githubusercontent.com/44600628/87881541-dc382a80-ca34-11ea-9d00-47cb77cbebbe.png)

* Entropy(Victim_Race)
![image](https://user-images.githubusercontent.com/44600628/87881553-fffb7080-ca34-11ea-92ae-f71dd40e8399.png)

* KNN(K-Nearest Neighbors)
Data : Victim_age, Person_type, Victim_race
Predict : Victim_gender
KNN 5, Accuracy : 0.6023839931885909
KNN 7, Accuracy : 0.5904640272456364


## 6. Data Evaluation
* Decision tree (Holdout Method)

![image](https://user-images.githubusercontent.com/44600628/87881642-93cd3c80-ca35-11ea-9e3f-cf38c7332e17.png)

* Decision tree (AdaBoost Method)

![image](https://user-images.githubusercontent.com/44600628/87881669-bbbca000-ca35-11ea-8293-aeddc806880d.png)

* KNN(Ada Boost Method)

KNN 5, Accuracy : 0.63495104299702
KNN 7, Accuracy : 0.6368667518092805

![image](https://user-images.githubusercontent.com/44600628/87881709-00483b80-ca36-11ea-9506-fdb0730f9e9d.png)

