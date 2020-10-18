The Place For Me (TPFM) public API is designed to allow you to create custom front-end implementations that utilize TPFM's datasets, as well as add more datasets to the database. Once a dataset is in the database, however, the actual data values are not accessible to the public, only the metadata necessary to use the API is exposed.

All api request endpoints need to be prefixed with prefixed with 'https://theplacefor.me/api'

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
        'housing',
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
```
##### Notes:
The idea is that client interfaces will use this data to create an input form where users can select options for each dataset, and then will use the '/scores' POST request to give them country rankings based on their input.

### Get List of Allowed Missing Data Handler Methods
'/missing-data-handler-methods' GET request
#### Request
Simple GET request.
#### Response
JSON Body


### Send Input Data and Get Country Scores Based on that Input
'/scores' POST request