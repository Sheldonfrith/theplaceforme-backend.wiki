# Country Definition 
### Or, how I chose what IS and what IS NOT a "country"...

** Please note my choices were purely motivated by making this API as useful as possible. I defined my country criteria based on what I thought would be best for the end users of the API (who I imagine are likely looking for a place to move or do business), NOT based on any ideology or belief. I  am NOT an authority/expert in on what "should" or "shouldn't" be called a "country". **

This API is based around a base geo-political unit called a "country". All data/results are divided and organized according to that unit. I had considered making it more granular than that, giving it the ability to look at sub-regions (states, provinces, cities, or bioregions) within countries, but I determined this was beyond what I could realistically achieve on my own given time and budget constraints.

#### In Brief:
All widely accepted sovereign states are countries as well as any dependent or disputed states who's local governments are autonomous from any other government excepting in matters of foreign policy/national defense. Autonomy from other governments primarily determined by whether residents/businesses in the local state have to pay taxes to any other government and whether the local government is able to control 90% of immigration without interference from any other government.

#### Example Edge-Cases:

### I am NOT an expert
** So if you notice that any of my information is wrong please let me know! I've done the best I can from online research, but I'm sure I've made many mistakes, and I will gladly correct them if pointed out to me. Thanks! **

##### Western Sahara
**NOT a country**
* Government is in exile, exert no real-world governance control over the majority of the territory. So no matter what policies the Western Sahara government sets, someone looking to move there or do business there will in reality be governed by the Morocco government who actually controls the area

##### Kosovo
**IS a country**
* Although other countries claim the territory as their own or do not recognize the Kosovo government, a person or business can still move to the area where they will in practice be governed by the Kosovo government and no other government

##### British Virgin Islands
**IS a country**
* Officially a dependent territory of the United Kingdom with all citizens also being automatic citizens of the UK. However in practice residents and businesses in the BVI are subject to the laws of the locally elected government (including taxation and immigration), with the UK government being mostly symbolic heads of state, except in military matters.

##### U.S. Virgin Islands
**NOT a country**
* Officially AND PRACTICALLY a dependent territory of the USA. The local government of the U.S. Virgin Islands do not control the taxation or immigration systems, these are determined by US federal law.

# Score and Rankings Calculation

First of all **Rankings** are just a country's *score* relative to the other countries.

Higher scores represent countries that are *better* matches for the input choices made, and lower scores are **worse**.

### Default Score Calculation
* This is currently the only supported method. *
#### Overview:
The algorithm iterates through each dataset (datasets with 'weight' = 0 are excluded from all calculations) calculates the scores for each country (as described below) and saves those scores and also adds them to the total scores for each country.

The per-dataset score calculation:
#### The Algorithm:
FOR EACH COUNTRY IN THE DATASET THAT *HAS* A NON-NULL VALUE (see below for how countries with null values are handled)
with that county's data referred to as 'currentValue':
* //calculate the initial score based on the country's (currentValue) proximity to the idealValue within the range of the whole dataset
* initScore = 100-((absolute|currentValue - idealValue|)/(dataMagnitude/100));
* //use the initScore's of all countries to calculate the rank of all countries relative to each other in order to apply normalization (normalization only applied to countries WITH data)
* reverseRank = (totalNumberOfCountries)-(rank-1)
* //get the score if 100% normalization applied
* normScore = (maxScore/maxRank) x reverseRank;
* //linear interpolation based on normPercent, a value somewhere between initScore and normScore
* interpolatedScore = normScore + (normPercent-normMax) x ((initScore-normScore)/(normMin-normMax));
* //apply weight
* finalScore = interpolatedScore x weight

#### Variable Definitions
* minValue = the lowest value in the dataset, belongs to a specific country, stored in the dataset metadata
* maxValue = the highest value in the dataset, belongs to a specific country, stored in the dataset metadata
* dataMagnitude = absolute |maxValue-minValue|
* idealValue = (chosen by API user) // A single number value, between (inclusive) minValue and maxValue
* weight = (chosen by API user) // A single integer value, from 0 to 100 (0 weight datasets are excluded, and this calculation does not apply to them) used to allow user to increase or decrease relative importance of each dataset in the final results
* normPercent = (chosen by API user or preset por-dataset) // a value between normMin and normMax denoting how normalized the dataset should be before score calculations, generally higher values should be used for highly-scewed datasets, and lower values or zero should be used for evenly distributed datasets
* normMin = 0 // the minimum allowed value for normPercent
* normMax = 100 // the maximum allowed value for normPercent
* currentValue = the dataset value for the current country in the loop, for example the number of people in the country when working with a population dataset
* totalNumberOfCountries = currently around 218, determined by the API (can get from '/countries' GET endpoint)

### Custom Score Calculation Function
*Coming soon.*

## How missing datapoints are handled
Missing datapoints are handled **after** all the scores for the countries **with** data are calculated **UNLESS** the "specificValue" method is detected. 

### Currently supported methods: 
(refered to as 'missingDataHandlerMethod's in the API)

*With all of these methods all countries that start out with no data will end up having the exact same score as each other, (the result of the method is applied to all missing data) these methods simply determine what that score will be.*

* 'average': average (mean) score of all the countries that DID have data
* 'median': middle-most score of all countries that DID have data (if there are an even number of countries with missing data then a value exactly between the two middlemost values will be used as the median
* 'mostFrequent': (a.k.a. "mode") most frequently occuring score from all the countries that had data (if there is a tie the median of the tied scores is used, if there are an even number of tied 'mostFrequent' values then the lower of the two middlemost values is used)
* 'worseThanPercentage': score will be worse than X percent of all the countries that had data, where X is a value you choose (pass X to '/scores' POST as "missingDataHandlerInput")
* 'betterThanPercentage': score will be better than X percent of all the countries that had data, where X is a value you choose (pass X to '/scores' POST as "missingDataHandlerInput")
* 'specificScore': score will be X where X is a value you choose (pass to 'scores' POST as missingDataHandlerInput)
* 'specificValue': if this method is chosen all countries with missing data will be assigned the value X (X chosen by the user passed to '/scores' POST as "missingDataHandlerInput") BEFORE ANY SCORES ARE CALCULATED, then all scores will be calculated as usual, the countries that started out with missing data being treated as if they always had data. 