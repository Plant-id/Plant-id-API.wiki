# Plant.id API v2 Documentation
[Plant.id](https://plant.id) offers a plant identification service based on machine learning. Once you [obtain the API key](https://web.plant.id/plant-identification-api/), you can try our example code to speed-up the development of your implementation.

## API description
Plant.id provides JSON REST API. 
Basic usage of the API is through POST and GET requests with Content-Type `application/json`. 
The POST requests usually contain your data in following format:
```
{
    "str_param": "value",
    "int_param": 123,
    ...
}
```
In this format images are decoded as [Base64 encoded](https://en.wikipedia.org/wiki/Base64) strings.

As alternative you can send your data with Content-Type `multipart/form-data`. In that case, images are send as files and your parameters as JSON string in the field `data`.

## Authentication
For authentication you need personal `api_key` ([request one here](https://admin.mlapi.ai/signup)).

The easiest way how to authenticate is to include `Api-Key` header with your `api_key`. 
For more authentication methods see [Authentication](https://github.com/flowerchecker/Plant-id-API/wiki/Authentication).

## API endpoints
* [**Plant Identification**](https://github.com/flowerchecker/Plant-id-API/wiki/Plant-identification) 🪴

* [**Plant Health Assessment**](https://github.com/flowerchecker/Plant-id-API/wiki/Plant-Health-Assessment) 🥀

* [API usage info](https://github.com/flowerchecker/Plant-id-API/wiki/Usage-info) ℹ️

* [Delete identification](https://github.com/flowerchecker/Plant-id-API/wiki/Delete-identification) 🗑️

## API features

- [Plant Details](https://github.com/flowerchecker/Plant-id-API/wiki/Plant-details)
- [Disease Details](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)
- [Similar Images](https://github.com/flowerchecker/Plant-id-API/wiki/Modifiers#similar-images)
- [Modifiers](https://github.com/flowerchecker/Plant-id-API/wiki/Modifiers)

## API response example
The result is in the JSON format.
- [Species identification response example](https://github.com/flowerchecker/Plant-id-API/blob/master/response_species_identification.json)
- [Health assessment response example](https://github.com/flowerchecker/Plant-id-API/blob/master/response_health_assessment.json)

- [Common API error responses](https://github.com/flowerchecker/Plant-id-API/wiki/Common-API-error-responses)❓

## Usage examples
- [Postman Collection](https://github.com/flowerchecker/Plant-id-API/blob/master/Plant.id%20API.postman_collection.json)
- [Python](https://github.com/flowerchecker/Plant-id-API/blob/master/python/sync_identification_example.py)
- [Java](https://github.com/flowerchecker/Plant-id-API/tree/master/java)
- [JavaScript](https://github.com/flowerchecker/Plant-id-API/blob/master/javascript/sync_identification_example.html)
- [node.js](https://github.com/flowerchecker/Plant-id-API/tree/master/node)
- [PHP](https://github.com/flowerchecker/Plant-id-API/blob/master/php/sync_identification_example.php)
- [Rust](https://github.com/flowerchecker/Plant-id-API/tree/master/rust/async)
- [Swift](https://github.com/flowerchecker/Plant-id-API/tree/master/swift)

## Online support
See our [FAQ](https://web.plant.id/faq/).

If you need help, contact us at [support@mlapi.ai](mailto:support@mlapi.ai).