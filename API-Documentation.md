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
JSON
##### Format:
List of objects `[{},{},{}...]`  each object in the list corresponding to a country
Country object format: 

```
{
        "id": integer 
        "updated_at": timestamp // last time this country's metadata was updated
        "alpha_three_code" => string // iso 3166, 3 characters, lower case, example for United States = 'usa'
        "alpha_two_code" => string // iso 3166, 2 characters, lower case, example for United States = 'us'
        "numeric_code" => integer // iso 3166, 3 digits, example for United States = 840
        "primary_name" => string // full English name of country (see Methodology for how 'primary_name's were chosen)
}
```


### Get Master List of Allowed Categories
'/categories' GET request

## Endpoints for adding datasets:

### Add Dataset to Database
'/datasets' POST request

## Endpoints for ranking countries based on their data:

### Get Datasets Meta-Info 
'/datasets' GET request

### Get List of Allowed Missing Data Handler Methods
'/missing-data-handler-methods' GET request

### Send Input Data and Get Country Scores Based on that Input
'/scores' POST request