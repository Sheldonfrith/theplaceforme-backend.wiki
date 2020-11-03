The Place For Me (TPFM) public API is designed to allow you to create custom front-end implementations that utilize TPFM's datasets, as well as add more datasets to the database. Once a dataset is in the database, however, the actual data values are not accessible to the public, only the metadata necessary to use the API is exposed.

All api request endpoints need to be prefixed with prefixed with 'http://api.theplacefor.me/'

# Endpoints:

## Endpoints for accessing key API metadata for all use cases:

### Get Master List of Countries
'/countries' GET request
#### Request
Simple GET request.
#### Response
##### Type:
JSON Body
##### Format:
List of objects `[{},{},{}...]`  each object in the list corresponding to a country
Country object format: 

```
{
        "id" : integer 
        "updated_at" : timestamp // last time this country's metadata was updated
        "alpha_three_code" : string // iso 3166, 3 characters, lower case, example for United States = 'usa'
        "alpha_two_code" : string // iso 3166, 2 characters, lower case, example for United States = 'us'
        "numeric_code" : integer // iso 3166, 3 digits, example for United States = 840
        "primary_name" : string // full English name of country (see Methodology for how 'primary_name's were chosen)
}
```
#### Notes: 
See the Methodology section if you are wondering how we decided what qualifies as a 'country' and what doesn't.

### Get Master List of Allowed Categories
'/categories' GET request
#### Request:
Simple GET request.
#### Response:
##### Type:
JSON Body
##### Format:
Simple list with string elements `["","",""...]`. String elements are the allowed category names, all lowercase.
#### Notes:
When submitting datasets please carefully consider what category that dataset belongs in. You can always recommend new categories to us.
The current allowed categories as of the time of this writing are: 
* 'demographics',
        'geography',
        'violence',
        'religion',
        'government',
        'economics',
        'immigration',
        'culture',
        'health',
        'environment',
        'travel',
        'education',
        'technology',
        'uncategorized',

***

## Endpoints for adding datasets:

### Add Dataset to Database
'/datasets' POST request
#### Request:
POST request
##### Type: 
JSON Body
##### Format:
JSON object with one key ('meta') pointing to a sub-object and all other keys corresponding exactly to the 'alpha_three_codes'
from the /countries GET endpoint holding the actual data for the dataset as values.
```
{
        'meta':{
                'long_name': required|string,
                'data_type': required|string,
                'country_id_type': required|string,
                'unit_description': required|string,
                'notes': optional|nullable|string,
                'category': required|string,
                'source_link': required if 'source_description' doesnt exist | url,
                'source_description': required if 'source_link' doesnt exist | string,
                },
        <Country-Alpha-Three-Code>: //actual data for this country here, data type must match what is specified in 'meta'->'data_type'
        <Country-Alpha-Three-Code>:(see above),
         etc...
}
```
##### Notes:

* The JSON must include ALL countries (get them from /countries GET endpoint)
* If the country doesn't have any data set its value to JSON's null type.
* 'data_type': Currently supported values: 'float','double','integer' ('boolean' coming soon)
* 'country_id_type' correspond to the fields returned by the /countries GET endpoint ('alpha_three_code', 'alpha_two_code', 'numeric_code','primary_name')
* 'long_name': a string describing the dataset in plain English. Current standard for creating 'long_name's is that this sentence should make sense: "What _Long_Name_Here_ would you prefer your country to have?"
* 'unit_description': precise and complete description of what the datasets values are describing
for example 'number of people per square kilometre' with numeric data values, or 'country is a monarchy?' for boolean values.
* 'category': must be one of the categories listed in the '/categories' GET endpoint
* 'source_link': must be a valid url, link to where the dataset data came from
* 'source_description': if dataset was not pulled mostly from a specific url describe where the dataset came from here
* 'notes': any additional information about the dataset that people should know, for example if
the source-link dataset's missing values have been filled in, indicate how they were filled in

#### Response:
Body will send 200 code if the dataset was added successfully. If the input data is invalid it will send a text body response indicating what went wrong.

***

## Endpoints for ranking countries based on their data:

### Get Datasets Meta-Info 
'/datasets' GET request
#### Request:
Simple GET request.
#### Response:
JSON Body
##### Format:
JSON array with object elements `[{},{},{}...]` each object element corresponding to a dataset. Object format:
```
        'id': integer // dataset's id
        'updated_at': timestamp // last time dataset was updated
        'long_name': string // name of the dataset, can be used in the format "What <'long_name'here> do you want your country to have?"
        'data_type': string // pass this on when getting the score
        'max_value': // (type determined by 'data_type') the highest value in the dataset
        'min_value': // (type determined by 'data_type') the lowest value in the dataset
        'source_link': url | nullable
        'source_description': string | nullable
        'unit_description': string 
        'notes': string 
        'category': string // use to improve user experience, separate datasets
        'distribution_map': json array // indexes correspond to %, from 0%-100% (increments of 1%), how many countries fall within that range of the total dataset range
        'missing_data_percentage': integer // represents the % of all countries in the dataset that DONT have valid data values

```
##### Notes:
The idea is that client interfaces will use this data to create an input form where users can select options for each dataset, and then will use the '/scores' POST request to give them country rankings based on their input.

### Get List of Allowed Missing Data Handler Methods
'/missing-data-handler-methods' GET request
#### Request:
Simple GET request.
#### Response:
##### Type:
JSON Body
##### Format:
An object where the keys are the names of all the allowed missing data handler methods and the values are objects with meta info about each method. Each meta-info object has the following format:
```
{
        'formattedName': string //a properly capitalized and formatted name for the method for displaying to users
        'requiresInput': boolean //indicates whether "missingDataHandlerInput" needs to be not-null when this method is used
        'description': string // short description of how the method works, it is recommended you direct your users to our methodology page for more detailed info
}
```
##### Notes:
Pass the desired string from this in the '/scores' POST request to tell the server how to handle countries with missing data
Available options (as of this edit); countries with missing data get scores according to...
* 'average': average score of all the countries that DID have data
* 'median': middle-most score of all countries that DID have data
* 'mostFrequent': most frequently occuring score (mode) from all the countries that DID have data (if there is a tie the median of the tied scores is used)
* 'worseThanPercentage': score will be worse than X percent of all the countries that DID have data, where X is a value you choose (pass X to '/scores' POST as missingDataHandlerInput)
* 'betterThanPercentage': score will be better than X percent of all the countries that DID have data, where X is a value you choose (pass X to '/scores' POST as missingDataHandlerInput)
* 'specificScore': score will be X where X is a value you choose (pass X to 'scores' POST as missingDataHandlerInput)
* 'specificValue': score will be calculated using default method as if the countries with missing data DID have data and it was equal to X where X is a value you choose (pass X to 'scores' POST as missingDataHandlerInput)



### Send Input Data and Get Country Scores Based on that Input
'/scores' POST request
#### Request:
##### Type:
POST with JSON Body and optional Query Parameters
##### Format:
JSON array containing object elements `[{},{},{}...]`. Each object element corresponds with a dataset in the database.
Each dataset object has this format:
```
{
        'id': required |integer // the id of the dataset
        'category': required | string // the category this dataset belongs to, can use custom categories, will be used to output score-by-category in the final results
        'weight': required | integer // the weight this dataset should be given in the final ranking, if this is set to zero the dataset will be ignored
        'idealValue': currently(required | number) future( required if customScoreFunction null | number or boolean) 
//^^ the value (within the min_value and max_value range for the dataset's data) that you prefer most, countries will be ranked by how closely their value for this dataset
        'customScoreFunction': (not supported yet, don't include or set to null) 
// Eventually you can input a custom function that accepts a single input which is the dataset value for a single country, your function should use that value to calculate a score for the country that is between the min and max possible scores (0-10000 currently)
        'missingDataHandlerMethod': required | string // must be one of the methods listed by the 
    '/missing-data-handler-methods' GET endpoint, tells the server how to calculate scores for countries
    with null data on a per-dataset basis (see info for that endpoint for details on each method)
        'missingDataHandlerInput': required only if the chosen 'missingDataHandlerMethod' requires it, used to allow more complex missingDataHandlerMethods
        'normalizationPercentage': required | integer | between 0-100 inclusive // used to tell the server how much normalization to apply to each dataset before calculating the scores, which helps give better results with datasets that have extreme outliers
}
```
Query Parameters:
* 'empty_response' = boolean, default false // set this to true and the server will not calculate anything and will send a response without any country scores/rankings... used for saving 'Scores Inputs', see below
* 'save', 'name', 'description', 'user_id' = all used only for saving '/scores POST' requests... see below ("To Save 'Scores Inputs'") for more information

##### Notes: 
Send this endpoint your dataset value preferences, using metadata from '/datasets' GET, and it will respond with the scores and rankings for all countries based on the 'idealValue's or 'customScoreFunction's, and 'missingDataHandlerMethods' you provide.

#### Response:
##### Type:
JSON Body
##### Format:
JSON Object with all keys corresponding to country 'alpha_three_code's (all countries included) `{'abc':{},'def':{}...}`. Each key points to an object with the following format:
```
{
        'primary_name': string // the full readable name of the country
        'totalScore': integer // the total score of the country, minimum score is 0, max is 10000 x the number of datasets with weights >0
        'rank': integer // the rank of this country relative to all other country's. rank 1 being the closest match to the input data given, etc.
        'percentile': integer // this country's relative position among the scores (not ranks) of other countries, 100% would be the highest score, 0% would be the worst score in the set
        'categoryBreakdown': object {
                ...for all categories included in the calculation
                <CATEGORY NAME AS STRING KEY>: integer // score total for that category, min=0 max=10000 x number of datasets in the category that were inculded in the calculation
        }
        'scoreBreakdown': object {
                ...for all datasets with weight above 0
                <DATASET'S ID AS STRING KEY>: object {
                        'score':integer // score for that dataset, min 0 max 10000
                        'rank':integer // this country's rank relative to other countries for this dataset only
                        'percentile':integer // this countries score relative to the scores of all other countries in this dataset, 0% being the worst score, 100% being the best score
                        'dataWasMissing': boolean // false if this country had data for this dataset, true if it didn't have data (in which case its score would have been calculated via the chosen missingDataHandlerMethod
                }
        }
}
```

IF Query Parameter 'empty_response' = true then there will be no response body.

##### Notes:
This ^ is the whole point of the API right here... Have fun!

## Saving and Loading Saved '/scores POST' Requests

### To Save "Scores Inputs":
The database automatically saves the request body of all requests sent to the '/scores POST' endpoint, these saved records are called "Scores Inputs". 
If you would like to make a request to that endpoint and prevent it from being saved set the 'save' query parameter (boolean with default of true) to false. 

If you are just trying to save, and don't care about the country scores/rankings right now please set the 'empty_response' query paramater to 'true' in your request to '/scores POST'.

The saved Scores Inputs object will always include the URL that the request came from, which helps us with statistics, security and can help you to narrow down results when trying to load Scores Inputs.

If you want to access the Scores Input in the future you should give it an identifying name, description, and associated 'user_id' if your consuming application has multiple users. In order to do this add these query parameters to your '/scores POST' request (only will work if 'save' parameter is true or not included): 
* 'name='(string, less than 45 characters)
* 'description='(string, less than 300 characters)
* 'user_id='(string, less than 100 characters)

### To Load "Scores Inputs":
'/scores' GET request
#### Request:
##### Type:
GET with optional Query Parameters
##### Format:
**No Query Parameters:**

If you send a request with no parameters to '/scores GET' you will receive a list of all saved 'Scores Inputs' (filtered based on what your API Key (coming soon) is authorized to see). See the 'Response' section for exactly what you will receive. Use this to provide lists of saved requests to your users and to help find the correct Query Parameters needed to actually retrieve the 'Scores Inputs' object you want.

**With Query Parameters:**

Include one or more of the following parameters in the request URL in order to retrieve the actual data for a specific 'Scores Inputs' object (see the 'response' section). NOTE: you can only retrieve a single Scores Inputs object at a time, the server will send the first one it finds that matches your query parameters.

**Query Params:**

* 'no_scores' -> boolean (default false) // if this is set to true then the response by the server will only include the original '/scores POST' request body and not any country scores or rankings

* 'id' -> integer // if a 'Scores Inputs' record that matches the 'id' param is found all other params will be ignored
* 'domain' -> string // will get first 'Scores Inputs' where 'domain' field exactly matches the provided string
* 'domain_includes' -> string // will get first 'Scores Inputs' where 'domain' field includes the provided string
* 'user_id' -> string // will get the first 'Scores Inputs' where 'user_id' field exactly matches the provided string
* 'name'-> string // will get the first 'Scores Inputs' where 'name' field exactly matches the provided string

##### How the server handles multiple query params when searching for saved 'Scores Inputs':
If you send a request with multiple query params (not referring to 'no_scores' param which has no effect on how the server searches for saved 'Scores Inputs') the server will return the first 'Scores Inputs' that matches ALL of the provided params (except if an 'id' field match is found, in which case all other params are ignored). If no 'Scores Inputs' match ALL of the provided params the server will respond with an error message.

#### Response:
##### Type:
JSON Body
##### Format:
**No Query Parameters:**

JSON list of objects [{},{},...] with each object holding the metadata for a single saved 'Scores Inputs' object.
Object structure:
```
{
        id: integer // unique among all saved 'Scores Inputs' in the database
        created_at: timestamp // the exact time this 'Scores Inputs' object was put in the database
        domain: string // the full domain name where the request to '/scores POST' came from for this 'Scores Inputs' object
        name: string or null // name provided with the 'name' query param in the original '/scores POST' request
        description: string or null // description provided with the 'description' query param in the original '/scores POST' request
        user_id: string or null // user_id provided with the 'user_id' query param in the original '/scores POST' request
}
```

**With Query Parameters**:

JSON list of 3 items. If 'no_scores' query param was set to 'true' then the last item in the list will be 'null', otherwise all items will be JSON objects. 
* The first item (index 0) is an object holding the metadata for the saved 'Scores Inputs' object with the exact same format as each 'Scores Inputs' metadata object that would be received from a '/scores GET' request with no query params (see above).
* The second item (index 1) is an object holding the actual 'Scores Inputs' object itself, which is exactly the same in content and format as the JSON body sent in the original request to '/scores POST'.
* The third item (index 2) is either null (if 'no_scores' = true) or is an object with exactly the same format as the response body received from '/scores POST' requests.

##### Notes:
The country scores/rankings returned when requesting a single 'Scores Inputs' object (see 'With Query Parameters' third item, above) is freshly calculated, and so is not guaranteed to be the same as the original country scores/rankings object sent in the response to the original '/scores POST' request.