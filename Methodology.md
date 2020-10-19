## Country Definition 
### Or, how I chose what IS and what IS NOT a "country"...

** Please note my choices were purely motivated by making this API as useful as possible. I defined my country criteria based on what I thought would be best for the end users of the API (who I imagine are likely looking for a place to move or do business), NOT based on any ideology or belief. I  am NOT an authority/expert in on what "should" or "shouldn't" be called a "country". **

This API is based around a base geo-political unit called a "country". All data/results are divided and organized according to that unit. I had considered making it more granular than that, giving it the ability to look at sub-regions (states, provinces, cities, or bioregions) within countries, but I determined this was beyond what I could realistically achieve on my own given time and budget constraints.

#### In Brief:
All widely accepted sovereign states are countries as well as any dependent or disputed states who's local governments are autonomous from any other government excepting in matters of foreign policy/national defense. Autonomy from other governments primarily determined by whether residents/businesses in the local state have to pay taxes to any other government and whether the local government is able to control 90% of immigration without interference from any other government.

#### Example Edge-Cases:

### I am NOT an expert
** So if you notice that any of my information is wrong please let me know! I've done the best I can from online research, but I'm sure I've made many mistakes, and I will gladly correct them if pointed out to me. Thanks! **

##### Western Sahara
* NOT a country *
* Government is in exile, exert no real-world governance control over the majority of the territory. So no matter what policies the Western Sahara government sets, someone looking to move there or do business there will in reality be governed by the Morocco government who actually controls the area

##### Kosovo
* IS a country *
* Although other countries claim the territory as their own or do not recognize the Kosovo government, a person or business can still move to the area where they will in practice be governed by the Kosovo government and no other government

##### British Virgin Islands
* IS a country *
* Officially a dependent territory of the United Kingdom with all citizens also being automatic citizens of the UK. However in practice residents and businesses in the BVI are subject to the laws of the locally elected government (including taxation and immigration), with the UK government being mostly symbolic heads of state, except in military matters.

##### U.S. Virgin Islands
* NOT a country *
* Officially AND PRACTICALLY a dependent territory of the USA. The local government of the U.S. Virgin Islands do not control the taxation or immigration systems, these are determined by US federal law.

# Score and Rankings Calculation

First of all * Rankings * are just a country's ** score ** relative to the other countries.

Higher scores represent countries that are ** better ** matches for the input choices made, and lower scores are ** worse **.

### Default Score Calculation
* This is currently the only supported method. *
#### Overview:
The algorithm iterates through each dataset (datasets with 'weight' = 0 are excluded from all calculations) calculates the scores for each country (as described below) and saves those scores and also adds them to the total scores for each country.

The per-dataset score calculation:
#### Variables:
* IdealValue = (chosen by API user) A single number value, within the range described by the Dataset.(min_value/max_value)
* Weight = (chosen by API user) A single integer value, from 0 to 100. (0 weight datasets are excluded, and this calculation does not apply to them)
* Normalization = 0-100
* Dataset = (predetermined, not chosen by API user) A list of all countries with their respective dataset values. For example for a 'total population' dataset the Dataset would hold country names pointing to that country's total population as a number.

 $onePercent = ($this->dataMagnitute*1.0)/100.0;
 $percentSimilarity = 100.0-(abs($specificValue - $this->idealValue)*1.0)/$onePercent;
 $weightedScore = $this->datasetWeight*$percentSimilarity;
 return (int) $weightedScore;

normalization applied only to the countries that DID have data
with scores for all countries (calculated using above method), rank the countries in reverse order (so the country with the highest score has the highest ranking, equal to the total number of countries) multiply the ranking by 
(((highest regular score possible (ex, 10000)/ (max rank (ex 200) ) * rank) = 100% normalized score
regScore = 
normScore = (maxScore/maxRank) *reverseRank;
actual score = normScore + (norm-normMax)*((regScore-normScore)/(normMin-normMax));
//linear interpolation

### Custom Score Calculation Function
* Coming soon. *

## How missing datapoints are handled
