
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

[features](https://github.com/alex31425/BDA696-MuTing/wiki/Features)
[dataset](https://raw.githubusercontent.com/alex31425/BDA696-MuTing/master/img/df_final.csv)

## Data Preparation

[Data source:](https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/5) The  baseball database is for the years 2007-2012 and include information not only for batter and pitcher but also for game related data such as team results, pregame data, and box score. 

Data preparation: Several temporary tables were created in order to generate final dataset table called data_final. The team_pitching_counts and pitcher_counts tables were joined by game_id and team_id to create team_pitching_count_c which is the master table for pitcher data.team_batting_counts team_pitching_count_c team_results boxscore We joined the data from Retrosheet and Baseball Savant together by game ID to extend each pitch data with the home plate umpire ID. We also removed consecutive game records from the data since consecutive games have different home umpires while sharing the same game ID. This resulted in a dataset with roughly 89 attributes and 842644 instances.


## Training and Feature Selection
## Evaluation
## Analysis, Discussion and Future Work
http://www.users.miamioh.edu/stephamd/papers/Baseball_Machine_Learning.pdf
https://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1310&context=cpesp
http://users.eecs.northwestern.edu/~syt3996/ml-final/final-report.html
https://journals.sagepub.com/doi/full/10.1177/2325967120963046
https://www.mlb.com/stats/pitching/grounded-into-double-plays?expanded=true
https://en.wikipedia.org/wiki/Baseball_statistics
https://github.com/Netflix/Hystrix/wiki#how
https://www.baseball-reference.com/bullpen/Baseball_statistics