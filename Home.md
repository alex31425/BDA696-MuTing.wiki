
# BDA-696  Machine Learning Engineering for Predicting Major League Baseball Team Wins

<div align="center">Mu-Ting Huang (mhuang7447@sdsu.edu)</div>
<div align="center">San Diego State University</div>
<div align="center">Big Data Analytics Program</div>

![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/baseballimage.jpg)
[Image source](https://www.techrepublic.com/article/throwing-a-fastball-how-the-minnesota-twins-are-using-machine-learning-to-analyze-mounds-of-data/)

<div align="center"></div>

1. [Introduction](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)
2. [Data Preparation](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#data-preparation) 
3. [Exploratory data analysis](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#exploratory-data-analysis)
4. [Machine Learning models](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#machine-learning-models)
5. [Feature Selection](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#feature-selection) 
6. [Development with docker and docker compose](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#development-with-docker-and-docker-compose) 
7. [Analysis, Discussion and Future Work](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#analysis-discussion-and-future-work) 
8. [Reference](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#reference)
## Introduction 

Statistics play an important role in baseball which makes comparisons between players on field performance easy, and these combined statistics can also evaluate each team overall performance for a given days. In this project, I used a historical dataset on a Major League Baseball (MLB) to derive meaningful insights into player and team performance and apply machine learning algorithms to project the a game result. This work analyzes the pitch and batter data with decision tree model, random forest model, K-Nearest model, Kernel SVM, and XGBoost model to study what factors would affect the teams’ performance.


## Data Preparation

* [Data source:](https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/5) The  baseball database is for the years 2007-2012 and include information not only for batter and pitcher but also for game related data such as team results, pregame data, and box score. 

* Data preparation: Several temporary tables were created in order to generate final dataset table called data_final. The team_pitching_counts and pitcher_counts tables were joined by game_id and team_id to create team_pitching_count_c which is the master table for pitcher The team_count_all table was created by joining team_batting_counts, team_pitching_count_c, team_results, and boxscore tables. Then, the roll_200_day is to store the baseball statistics for the features. The data_final table [(dataset)](https://raw.githubusercontent.com/alex31425/BDA696-MuTing/master/img/df_final.csv) is the master table for each features which resulted in a dataset with 40 attributes (35 [features](https://github.com/alex31425/BDA696-MuTing/wiki/Features-list-&-Charts-Plots#feature-list) and 5 attributes for joining table and reference) and 16188 instances. In addition, in order to separate the batter and pitcher features, for each feature of pitcher, the column name is changed by using SQL change column function.   

* Missing values & Issues: Some attributes such as [Quality start](https://en.wikipedia.org/wiki/Quality_start) that may be good features that improve the accuracy for the models but no information provided for how many earned runs for one particular pitcher. The other issue is building features for bullpen pitchers. Usually, according one [study](https://fivethirtyeight.com/features/relievers-have-broken-baseball-we-have-a-plan-to-fix-it/), there are more than one relievers per team per game so if add this attribute to the master dataset, there could be more than one team involved in a particular game. One of the methods to fix it is to sum the number of bullpen pitchers before join it to the master table.
Regarding the missing values, although there are tons of statistics to measure players' performance, not every statistics occurred every game. For example, [Intentional base on balls](https://en.wikipedia.org/wiki/Intentional_base_on_balls) or [Ground ball/fly ball ratio](https://en.wikipedia.org/wiki/Ground_ball/fly_ball_ratio) is not happened every single game so when SQL does the calculation if either denominator or numerator is 0, it will show N/A for that cell. Therefore, this issue can be fix by using fillna function, replace the N/A with 0.\
[Back to the top](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)

## Exploratory data analysis 
The features were split into continuous and categorical independent variable and the dataset becomes three sub-set : continuous & continuous , continuous & categorical, and categorical  & categorical in order to see the its correlation matrix. Since all features are continuous variables, there is only one correlation matrix shown below. By examining correlation matrix and Variance Inflation Factor (VIF), we can check if two or more independent variables are linearly related. If the correlation between variable is close to 1 or -1, these two variables have multicollinearity. If the color of the cell in correlation matrix is close to yellow, the higher the correlation ratio. we can see that these variables' correlation ratio is higher than 0.8. 
['BABIP_diff',
 'HRH_diff',
 'ISO_diff',
 'SLG_diff',
 'OBP_diff',
 'OBS_diff',
 'RC_diff',
 'TB_diff',
 'TOB_diff',
 'P_GBFB_diff',
 'P_HR9_diff',
 'P_SIP_diff',
 'P_BB_diff']
These variable could be dropped to see if this can help improve the accuracy of machine learning models.\
\
Next, I ran the regression model fitted summary for each feature to see their t and p value [(Feature score matrix)](https://github.com/alex31425/BDA696-MuTing/wiki/Features-list-&-Charts-Plots#comparison) and their distribution by see the distribution plot. T value is the calculated difference represented in units of standard error. The greater the magnitude of T, there is greater evidence that there is a significant difference. If the feature's t value is smaller than 2 and -2, these features could be dropped to see if the models' accuracy improve or not. \
\
In order to see how does each feature interact with the target variable, the MeanSquaredDiff-UnWeighted and MeanSquaredDiff-Weighted were calculated. Please see this page for [more information and formula](https://teaching.mrsharky.com/sdsu_fall_2020_lecture06.html#/6/0/6). Here is list of 
 [MeanSquaredDiff-Weighted](https://github.com/alex31425/BDA696-MuTing/wiki/Features-list-&-Charts-Plots#comparison). In addition, all features were brute forced to check if new features would come up to better predict the target variable. There are total 592 combinations for all features and we could check if any of these combinations could be used by calculating both weighted and unweighted difference with mean of response. Here is the [detailed information for brute force](https://teaching.mrsharky.com/sdsu_fall_2020_lecture07.html#/13/2/6).

![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/win.png)
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/corrlation%20plot.png)\
[Back to the top](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)

## Machine Learning models
Before building machine learning models, it is important to prepare data prior to modeling. This may involve replacing missing values, scaling numerical values, and one hot encoding categorical data. Data transforms can be performed using the scikit-learn library; for example, the SimpleImputer class can be used to replace missing values, the MinMaxScaler class can be used to scale numerical values, and the OneHotEncoder can be used to encode categorical variables. The [ColumnTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html) is a class in the scikit-learn Python machine learning library that allows you to apply data preparation transforms. The categorical and numerical columns is first being identified and then use ColumnTransformer to transfer data. Second, use [sklearn.model_selection train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html) to split arrays into train and test subsets. We are ready to build the machine learning models. Here are the models I am going to train and test the data.
 
* [Decision Tree Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html#sklearn.tree.DecisionTreeClassifier) \
Decision tree algorithms work by constructing a “tree.” A decision tree is a supervised machine learning algorithm that can be used for both classification and regression problems. A decision tree is simply a series of sequential decisions made to reach a specific result. Decision trees over other machine learning algorithms is how easy they make it to visualize data.\
As you can see below Confusion Matrix, the accuracy rate is round 50%

![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20DT.png)


* [Random Forest Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)\
Random Forest is a tree-based algorithm that randomly creates decision trees. The random forest then combines the results of each random tree to generate the final output. Random forests are commonly reported to have higher accuracy than other learning algorithms.\
The accuracy rate increased a little to 51% for the Random Forest model.

![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20RF.png)


* [XGBoost](https://xgboost.readthedocs.io/en/latest/)\
XGBoost is termed as Extreme Gradient Boosting algorithm works by boosting trees and makes use of a gradient descent algorithm which is the reason that it is called Gradient Boosting. XGBoost uses a continuous score assigned to each leaf which is summed up and provides the final prediction. This allows the algorithm to sequentially grow the trees and learn from previous iterations. The whole idea is to correct the previous mistake done by the model, learn from it and its next step improves the performance. The previous results are rectified, and performance is enhanced.\
The accuracy rate hovered over 50% for the XGBoost model.

### Confusion Matrix XGBoost
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20XGB.png)

* [KNeighbors Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)\
k-nearest neighbors algorithm (KNN) can be used for classification and regression problems. The KNN algorithm assumes similar things are near to each other. In other words, it assumes the similarity between the test data and training data and put the test data into the category that is most similar to the available categories.\
The accuracy rate (53%) for the KNeighbors model is the highest among these models. 

### Confusion Matrix KNN
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20KN.png)

* [Support Vector Machines](https://scikit-learn.org/stable/modules/svm.html)\
Support Vector Machines (SVM) is a learning algorithms that analyze data for classification and regression analysis.Support Vector Machines outputs an optimal line of separation between the classes based on the training data served as input. This line of separation is called a hyperplane in a multi dimensional environment.\
The Support Vector also got The highest accuracy rate (53%). 

### Confusion Matrix SVM
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20SVM.png)

### Plot
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/Comparative%20of%20different%20classification%20algorithms.png)\
[Back to the top](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)


## Feature Selection

### Measure metrics used on Feature selection
* Correlation ratio
	 
Correlation ratio is a coefficient of nonlinear association, which indicates the relationship between each variable in a dataset and ranges between 1 and -1. A correlation of 1 shows a perfect positive correlation. One the other hand, if the correlation between two variables is -1, these two variables have perfect negative correlation. 
* VIF

Variance inflation factor measures if there is a multicollinearity in regression analysis, indicating the increase in the variance of a regression coefficient as a result of collinearity. Variance inflation factor is the quotient of the variance in a model with multiple terms by the variance of a model with one term alone and calculated as: 1/ (1-R2)
Rules for identifying collinearity using VIF technique :

    1.If all values of VIF are near 1 indicates no collinearity between the predictor variables
    2.VIF of >1 to 5 indicates moderate collinearity
    3.VIF of >5 indicates serious collinearity

* Feature importance score

Feature importance Feature importance refers to techniques that assign a score to input features based on how useful they are at predicting a target variable.

* T-value, and MeanSquaredDiff, and brute force method


### XGBoost feature importance
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/FI%20XGB.png)
### Decision tree feature importance
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/FI%20DT.png)
### Random Forest feature importance
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/FI%20Random.png)

This link shows a summary table : [Comparative of different classification algorithms](https://github.com/alex31425/BDA696-MuTing/wiki/Features-list-&-Charts-Plots#comparison) and used [nlargest](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.nlargest.html) to filter the features and then found that MSDw value larger than 0.5 [feature list](https://github.com/alex31425/BDA696-MuTing/wiki/Features-list-%26-Charts-Plots/_edit#final-feature) has the most average accuracy rate increased (0.01). This dose not improve our model accuracy much. More works can be done to improve the model accuracy such as add more features and [Cross-Validation](https://scikit-learn.org/stable/modules/cross_validation.html) for model evaluation.     
[Back to the top](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)

## Development with Docker and docker-compose
This project is reproducible. 
* [Windows Subsystem for Linux Installation](https://docs.microsoft.com/en-us/windows/wsl/install-win10#manual-installation-steps)
* Install [MariaDB](https://mariadb.com/kb/en/getting-installing-and-upgrading-mariadb/), [Docker Engine](https://docs.docker.com/engine/install/), and [Docker Compose](https://docs.docker.com/compose/install/)
* Clone the repository `git clone https://github.com/alex31425/BDA696-MuTing.git` and download the [database](https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/5)
* Rename the BDA696 Final folder to docker-build and open final.py to change SQL password and username `sql.connect(host = 'db',user="YOURUSERNAME", password="YOURPASSWORD", database="baseball") `. Also the username and password in SQLBASH.sh `mysql -h db -p"YOURPASSWORD" -u "YOURUSERNAME"-e`
* Build the Docker `docker-compose build` to set up the environment
* Run the Docker `docker-compose up` and it will take approximately two hours to run and output files 
* The outputs will be saved in the 'results' folder\
[Back to the top](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)

## Analysis, Discussion and Future Work

The goal for machine learning is to find out which model is better to predict the target variable. More works can be done for machine learning modeling especially in feature engineering. Data plays a crucial role in machine learning modeling. Feature engineering is the process of transforming raw data into features that better represent the underlying problem to the predictive models, resulting in improved model accuracy. A feature is an attribute that is useful or meaningful to the problem. With good features, the result could address the underlying problem and a representation of all the data you have available. In a given dataset, there are some features that will be more important than others in terms of model accuracy by calculating feature importance score.\
\
In the baseball dataset I used to train our machine learning models, I did not use some attributes related to bullpen, time differences, and stolen base
which could be good features to improve model accuracy. Due to time constraints, I did not dig into these attributes to see if these features could be aggregated or combined to create new features.\
\
There are many tools that we can use to determine if the attribute is good at predicting the target variable. I listed a few tools such as correlation ratio, VIF, MSE and feature importance score. For this project, I also can combine the scores generated by these tools to have different feature combinations and test which combination has the highest model accuracy. This [article](https://machinelearningmastery.com/feature-selection-with-numerical-input-data/) shows how to perform feature selection and may improve model accuracy by using the methods in that article.\
\
I also can use correlation ratio between target and attribute to measure if any attributes are there that have high positive relationship with the target attribute which we can keep them to improve the model’s performance, on the other hand, we can drop the negative correlation ratio, making sure every attribute in the dataset has improved the accuracy of the models.\
[Back to the top](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)
## Reference

* http://www.users.miamioh.edu/stephamd/papers/Baseball_Machine_Learning.pdf
* https://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1310&context=cpesp
* http://users.eecs.northwestern.edu/~syt3996/ml-final/final-report.html
* https://journals.sagepub.com/doi/full/10.1177/2325967120963046
* https://www.mlb.com/stats/pitching/grounded-into-double-plays?expanded=true
* https://en.wikipedia.org/wiki/Baseball_statistics
* https://github.com/Netflix/Hystrix/wiki#how
* https://www.baseball-reference.com/bullpen/Baseball_statistics
* https://www.tablesgenerator.com/markdown_tables
* https://machinelearningmastery.com/columntransformer-for-numerical-and-categorical-data/
* https://machinelearningmastery.com/columntransformer-for-numerical-and-categorical-data/
* https://machinelearningmastery.com/feature-selection-with-numerical-input-data/
* https://machinelearningmastery.com/repeated-k-fold-cross-validation-with-python/
