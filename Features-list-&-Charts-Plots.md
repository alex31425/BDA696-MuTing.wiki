## Feature list
| Feature                                                                     	| Description                           	| Detailed description & formula                                        	|
|-----------------------------------------------------------------------------	|---------------------------------------	|-----------------------------------------------------------------------	|
| Batting feature                                                             	|                                       	|                                                                       	|
| BA_diff                                                                     	| Batting average                       	| https://en.wikipedia.org/wiki/Batting_average_(baseball)              	|
| BABIP_diff                                                                  	| Batting average on balls in play      	| https://en.wikipedia.org/wiki/Batting_average_on_balls_in_play        	|
| BBK_diff                                                                    	| walk-to-strikeout ratio (BB/K)        	| https://en.wikipedia.org/wiki/Walk-to-strikeout_ratio                 	|
| GBFB_diff                                                                   	| Ground ball/fly ball ratio            	| https://en.wikipedia.org/wiki/Ground_ball/fly_ball_ratio              	|
| HBP_diff                                                                    	| Hit by pitch                          	| https://en.wikipedia.org/wiki/Hit_by_pitch                            	|
| HR_diff                                                                     	| Home run                              	| https://en.wikipedia.org/wiki/Home_run                                	|
| HRH_diff                                                                    	| Home runs per hit                     	| https://en.wikipedia.org/wiki/Home_runs_per_hit                       	|
| IBB_diff                                                                    	| Intentional base on balls             	| https://en.wikipedia.org/wiki/Intentional_base_on_balls               	|
| ISO_diff                                                                    	| Isolated Power                        	| https://en.wikipedia.org/wiki/Isolated_Power                          	|
| SLG_diff                                                                    	| Slugging percentage                   	| https://en.wikipedia.org/wiki/Slugging_percentage                     	|
| OBP_diff                                                                    	| On-base percentage                    	| https://en.wikipedia.org/wiki/On-base_percentage                      	|
| OBS_diff                                                                    	| On-base plus slugging                 	| https://en.wikipedia.org/wiki/On-base_plus_slugging                   	|
| PAK_diff                                                                    	| Plate appearances per strikeout       	| https://en.wikipedia.org/wiki/Plate_appearances_per_strikeout         	|
| RC_diff                                                                     	| Runs created                          	| https://en.wikipedia.org/wiki/Runs_created                            	|
| SF_diff                                                                     	| Sacrifice fly                         	| https://en.wikipedia.org/wiki/Sacrifice_fly                           	|
| SB_diff                                                                     	| Sacrifice bunt                        	| https://en.wikipedia.org/wiki/Sacrifice_bunt                          	|
| SFSB_diff                                                                   	| Sacrifice fly + Sacrifice bunt        	|                                                                       	|
| TB_diff                                                                     	| Total bases                           	| https://en.wikipedia.org/wiki/Total_bases                             	|
| TOB_diff                                                                    	| Times on base                         	| https://en.wikipedia.org/wiki/Times_on_base                           	|
| DP_diff                                                                     	| Double play                           	| https://en.wikipedia.org/wiki/Double_play                             	|
| E_diff                                                                      	| Error                                 	| https://en.wikipedia.org/wiki/Error_(baseball)                        	|
|                                                                             	|                                       	|                                                                       	|
| Pitching feature                                                            	|                                       	|                                                                       	|
| P_BBP_diff                                                                  	| Bases on balls per 9 innings pitched  	| https://en.wikipedia.org/wiki/Bases_on_balls_per_nine_innings_pitched 	|
| P_DICE_diff                                                                 	| Defense-Independent Component ERA     	| https://en.wikipedia.org/wiki/Defense-Independent_Component_ERA       	|
| P_ERA                                                                       	| Earned run average                    	| https://en.wikipedia.org/wiki/Earned_run_average                      	|
| P_GBFB_diff                                                                 	| Ground ball/fly ball ratio            	| https://en.wikipedia.org/wiki/Ground_ball/fly_ball_ratio              	|
| P_HBP_diff                                                                  	| Hit by pitch                          	| https://en.wikipedia.org/wiki/Hit_by_pitch                            	|
| P_HR_diff                                                                   	| Home runs allowed                     	| https://en.wikipedia.org/wiki/Home_runs_allowed                       	|
| P_HR9_diff                                                                  	| Home runs per nine innings            	| https://en.wikipedia.org/wiki/Home_runs_per_nine_innings              	|
| P_K_diff                                                                    	| Strikeout                             	| https://en.wikipedia.org/wiki/Strikeout                               	|
| P_PFR_diff                                                                  	| Power finesse ratio                   	| https://en.wikipedia.org/wiki/Power_finesse_ratio                     	|
| P_WHIP_diff                                                                 	| Walks plus hits per inning pitched?   	| https://en.wikipedia.org/wiki/Walks_plus_hits_per_inning_pitched      	|
| P_DP_diff                                                                   	| Double_Play                           	|                                                                       	|
| P_SIP_diff                                                                  	| Strikeouts divided by innings pitched 	|                                                                       	|
| P_BB_diff                                                                   	| Walk divided by innings pitched       	|                                                                       	|
| P_SBB_diff                                                                  	| Strikeout to walk ratio               	|                                                                       	|
|                                                                             	|                                       	|                                                                       	|
|                                                                             	|                                       	|                                                                       	|
| Reference                                                                   	|                                       	|                                                                       	|
| https://en.wikipedia.org/wiki/Baseball_statistics                           	|                                       	|                                                                       	|
| https://www.mlb.com/stats/pitching/grounded-into-double-plays?expanded=true 	|                                       	|                                                                       	|

## Comparison 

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

## Final feature
| Feature     	|
|-------------	|
| GBFB_diff   	|
| HBP_diff    	|
| HR_diff     	|
| HRH_diff    	|
| IBB_diff    	|
| SF_diff     	|
| SB_diff     	|
| SFSB_diff   	|
| DP_diff     	|
| E_diff      	|
| P_BBP_diff  	|
| P_DICE_diff 	|
| P_ERA       	|
| P_GBFB_diff 	|
| P_HBP_diff  	|
| P_HR_diff   	|
| P_HR9_diff  	|
| P_DP_diff   	|