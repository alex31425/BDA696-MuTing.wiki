
# BDA-696  Machine Learning Engineering for Predicting Major League Baseball Team Wins

<div align="center">Mu-Ting Huang (mhuang7447@sdsu.edu)</div>
<div align="center">San Diego State University </div>
<div align="center">Big Data Analytics Program </div>

![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/baseballimage.jpg)
[Image source](https://www.techrepublic.com/article/throwing-a-fastball-how-the-minnesota-twins-are-using-machine-learning-to-analyze-mounds-of-data/)

<div align="center"></div>

1. [Introduction](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#introduction)
2. [Data Preparation](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#data-preparation) 
3. [Training and Feature Selection](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#training-and-feature-selection)  
4. [Evaluation](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#evaluation) 
5. [Analysis, Discussion and Future Work](https://github.com/alex31425/BDA696-MuTing/wiki/Home/_edit#analysis-discussion-and-future-work) 
## Introduction 

Statistics play an important role in baseball which makes comparisons between players on field performance easy, and these combined statistics can also evaluate each team overall performance for a given days. In this project, I used a historical dataset on a Major League Baseball (MLB) to derive meaningful insights into player and team performance and apply machine learning algorithms to project the a game result. This work analyzes the pitch and batter data with decision tree model, random forest model, K-Nearest model, Kernel SVM, and XGBoost model to study what factors would affect the teams’ performance.


## Data Preparation

* [Data source:](https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/5) The  baseball database is for the years 2007-2012 and include information not only for batter and pitcher but also for game related data such as team results, pregame data, and box score. 

* Data preparation: Several temporary tables were created in order to generate final dataset table called data_final. The team_pitching_counts and pitcher_counts tables were joined by game_id and team_id to create team_pitching_count_c which is the master table for pitcher The team_count_all table was created by joining team_batting_counts, team_pitching_count_c, team_results, and boxscore tables. Then, the roll_200_day is to store the baseball statistics for the features. The data_final table [(dataset)](https://raw.githubusercontent.com/alex31425/BDA696-MuTing/master/img/df_final.csv) is the master table for each features which resulted in a dataset with 40 attributes (35 [features](https://github.com/alex31425/BDA696-MuTing/wiki/Features) and 5 attributes for joining table and reference) and 16188 instances. In addition, in order to separate the batter and pitcher features, for each feature of pitcher, the column name is changed by using SQL change column function.   

* Missing values & Issues: Some attributes such as [Quality start](https://en.wikipedia.org/wiki/Quality_start) that may be good features that improve the accuracy for the models but no information provided for how many earned runs for one particular pitcher. The other issue is building features for bullpen pitchers. Usually, according one [study](https://fivethirtyeight.com/features/relievers-have-broken-baseball-we-have-a-plan-to-fix-it/), there are more than one relievers per team per game so if add this attribute to the master dataset, there could be more than one team involved in a particular game. One of the methods to fix it is to sum the number of bullpen pitchers before join it to the master table.
Regarding the missing values, although there are tons of statistics to measure players' performance, not every statistics occurred every game. For example, [Intentional base on balls](https://en.wikipedia.org/wiki/Intentional_base_on_balls) or [Ground ball/fly ball ratio](https://en.wikipedia.org/wiki/Ground_ball/fly_ball_ratio) is not happened every single game so when SQL does the calculation if either denominator or numerator is 0, it will show N/A for that cell. Therefore, this issue can be fix by using fillna function, replace the N/A with 0.
   


## Training and Feature Selection
## Evaluation
|  	| Feature 	| predictor_type 	| Score_DTR 	| score_RFR 	| Score_XGB 	| t_score 	| VIF 	| MSDw 	|
|-	|-	|-	|-	|-	|-	|-	|-	|-	|
| 22 	| P_DICE_diff 	| continuous 	| 0.03312 	| 0.0313 	| 0.02754 	| -2.787378 	| 1.198424633 	| 135.261 	|
| 19 	| DP_diff 	| continuous 	| 0.02109 	| 0.01971 	| 0.030400001 	| 0.063589 	| 2.739423665 	| 6.488 	|
| 15 	| SB_diff 	| continuous 	| 0.01731 	| 0.02525 	| 0.02782 	| -1.070902 	| 4.829041804 	| 6.447 	|
| 7 	| IBB_diff 	| continuous 	| 0.02579 	| 0.02492 	| 0.03052 	| 3.320833 	| 3.347279083 	| 6.334 	|
| 21 	| P_BBP_diff 	| continuous 	| 0.03416 	| 0.0321 	| 0.027659999 	| -2.975748 	| 68.53762961 	| 5.338 	|
| 4 	| HBP_diff 	| continuous 	| 0.02043 	| 0.02621 	| 0.02929 	| 0.602916 	| 4.684628798 	| 4.256 	|
| 25 	| P_HBP_diff 	| continuous 	| 0.02822 	| 0.02663 	| 0.02737 	| 2.81339 	| 4.627478131 	| 3.72 	|
| 14 	| SF_diff 	| continuous 	| 0.025 	| 0.02443 	| 0.027720001 	| 2.621513 	| 6.976182874 	| 3.343 	|
| 20 	| E_diff 	| continuous 	| 0.03034 	| 0.02651 	| 0.027869999 	| -0.946221 	| 5.06928417 	| 2.68 	|
| 3 	| GBFB_diff 	| continuous 	| 0.0195 	| 0.02128 	| 0.02957 	| -0.129029 	| 11.72285596 	| 2.523 	|
| 16 	| SFSB_diff 	| continuous 	| 0.02538 	| 0.02715 	| 0.029300001 	| 1.195985 	| 15.08797486 	| 1.774 	|
| 5 	| HR_diff 	| continuous 	| 0.02564 	| 0.02805 	| 0.028999999 	| 4.694667 	| 412.6844198 	| 1.475 	|
| 24 	| P_GBFB_diff 	| continuous 	| 0.02416 	| 0.02091 	| 0.027000001 	| 0.797267 	| 11.59481642 	| 1.31 	|
| 6 	| HRH_diff 	| continuous 	| 0.02822 	| 0.02944 	| 0.03087 	| 4.44558 	| 373.4579636 	| 1.303 	|
| 27 	| P_HR9_diff 	| continuous 	| 0.03116 	| 0.03119 	| 0.0273 	| -3.069097 	| 175.7092973 	| 1.048 	|
| 26 	| P_HR_diff 	| continuous 	| 0.02598 	| 0.02881 	| 0.030549999 	| -2.796248 	| 200.9212228 	| 0.825 	|
| 23 	| P_ERA 	| continuous 	| 0.03695 	| 0.03228 	| 0.028209999 	| -2.073511 	| 15.37530193 	| 0.657 	|
| 2 	| BBK_diff 	| continuous 	| 0.04245 	| 0.03251 	| 0.028379999 	| 3.099698 	| 175.5171843 	| 0.491 	|
| 8 	| ISO_diff 	| continuous 	| 0.02897 	| 0.03078 	| 0.03011 	| 4.198366 	| 290.0147748 	| 0.326 	|
| 12 	| PAK_diff 	| continuous 	| 0.03657 	| 0.03182 	| 0.02616 	| 0.923578 	| 388.9430219 	| 0.224 	|
| 13 	| RC_diff 	| continuous 	| 0.0233 	| 0.02876 	| 0.03029 	| 3.687773 	| 1045.81443 	| 0.2 	|
| 28 	| P_K_diff 	| continuous 	| 0.03311 	| 0.03134 	| 0.0263 	| 3.801923 	| 603.6851488 	| 0.195 	|
| 18 	| TOB_diff 	| continuous 	| 0.03623 	| 0.03095 	| 0.027969999 	| 3.072029 	| 13530.25063 	| 0.113 	|
| 17 	| TB_diff 	| continuous 	| 0.02787 	| 0.03007 	| 0.028999999 	| 3.554302 	| 13205.15187 	| 0.11 	|
| 1 	| BABIP_diff 	| continuous 	| 0.02955 	| 0.03058 	| 0.025800001 	| 0.624989 	| 5378.42857 	| 0.097 	|
| 9 	| SLG_diff 	| continuous 	| 0.02152 	| 0.02948 	| 0.027240001 	| 4.496107 	| 101742.3973 	| 0.075 	|
| 0 	| BA_diff 	| continuous 	| 0.02593 	| 0.03029 	| 0.02935 	| 0 	| 10391.91387 	| 0.048 	|
| 11 	| OBS_diff 	| continuous 	| 0.02694 	| 0.02903 	| 0.030160001 	| 4.708695 	| 275098.4103 	| 0.047 	|
| 10 	| OBP_diff 	| continuous 	| 0.03643 	| 0.03076 	| 0.026860001 	| 3.802646 	| 81180.33127 	| 0.047 	|
| 34 	| P_SBB_diff 	| continuous 	| 0.04799 	| 0.0331 	| 0.03193 	| 5.352047 	| 211.7328019 	| 0 	|
| 32 	| P_SIP_diff 	| continuous 	| 0.0237 	| 0.03018 	| 0.02715 	| 2.936426 	| 3443.639151 	| 0 	|
| 29 	| P_PFR_diff 	| continuous 	| 0.02596 	| 0.03014 	| 0.02678 	| 0.130277 	| 4531.208083 	| 0 	|
| 31 	| P_DP_diff 	| continuous 	| 0.01918 	| 0.02089 	| 0.032469999 	| -0.599128 	| 2.504499389 	| 0 	|
| 33 	| P_BB_diff 	| continuous 	| 0.03268 	| 0.03185 	| 0.03018 	| -4.40608 	| 502.7151312 	| 0 	|
| 30 	| P_WHIP_diff 	| continuous 	| 0.02914 	| 0.0313 	| 0.025900001 	| -5.183172 	| 796.1256684 	| 0 	|
## Analysis, Discussion and Future Work
### XGBoost feature importance
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/FI%20XGB.png)
### Decision tree feature importance
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/FI%20DT.png)
### Random Forest feature importance
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/FI%20Random.png)
### Plot
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/Comparative%20of%20different%20classification%20algorithms.png)
### Confusion Matrix Decision tree
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20DT.png)
### Confusion Matrix KNN
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20KN.png)
### Confusion Matrix Random Forest
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20RF.png)
### Confusion Matrix SVM
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20SVM.png)
### Confusion Matrix XGBoost
![](https://github.com/alex31425/BDA696-MuTing/blob/master/img/CM%20XGB.png)
http://www.users.miamioh.edu/stephamd/papers/Baseball_Machine_Learning.pdf
https://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1310&context=cpesp
http://users.eecs.northwestern.edu/~syt3996/ml-final/final-report.html
https://journals.sagepub.com/doi/full/10.1177/2325967120963046
https://www.mlb.com/stats/pitching/grounded-into-double-plays?expanded=true
https://en.wikipedia.org/wiki/Baseball_statistics
https://github.com/Netflix/Hystrix/wiki#how
https://www.baseball-reference.com/bullpen/Baseball_statistics
https://www.tablesgenerator.com/markdown_tables