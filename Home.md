**❗Check [documentation for API v3](https://plant.id/docs)!**

# Plant.id API v2 Documentation
[Plant.id](https://plant.id) offers a machine learning-based plant identification service. Once you have [obtained the API key](https://web.plant.id/plant-identification-api/), you can try out our sample code to speed up the development of your implementation.

## API description
Plant.id provides JSON REST API. 
Basic usage of the API is via POST and GET requests with Content-Type `application/json`. 
The POST requests typically contain your data in the following format:
```
{
    "str_param": "value",
    "int_param": 123,
    ...
}
```
In this format, images are decoded as [Base64 encoded](https://en.wikipedia.org/wiki/Base64) strings.

Alternatively, you can send your data with Content-Type `multipart/form-data`. In this case, images will be sent as files and your parameters as JSON strings in the `data` field. Even if you don't want to send any additional parameters, the `data` field must be present as empty JSON {}.

## Authentication
For authentication you will need a personal `api_key` ([get one here](https://admin.mlapi.ai/signup)).

The easiest way how to authenticate is to include the `Api-Key` header with your `api_key`. 
For other authentication methods see [Authentication](https://github.com/flowerchecker/Plant-id-API/wiki/Authentication).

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
The result is in JSON format.
- [Species identification response example](https://github.com/flowerchecker/Plant-id-API/blob/master/response_species_identification.json)
- [Health assessment response example](https://github.com/flowerchecker/Plant-id-API/blob/master/response_health_assessment.json)

- [Common API error responses](https://github.com/flowerchecker/Plant-id-API/wiki/Common-API-error-responses)❓

## Usage examples
- [Postman Collection](https://github.com/flowerchecker/Plant-id-API/blob/master/Plant.id%20API.postman_collection.json)
- [Python](https://github.com/flowerchecker/Plant-id-API/tree/master/python)
- [Java](https://github.com/flowerchecker/Plant-id-API/tree/master/java)
- [JavaScript](https://github.com/flowerchecker/Plant-id-API/blob/master/javascript/sync_identification_example.html)
- [node.js](https://github.com/flowerchecker/Plant-id-API/tree/master/node)
- [PHP](https://github.com/flowerchecker/Plant-id-API/blob/master/php/sync_identification_example.php)
- [Rust](https://github.com/flowerchecker/Plant-id-API/tree/master/rust/async)
- [Swift](https://github.com/flowerchecker/Plant-id-API/tree/master/swift)

## Online support
See our [FAQ](https://web.plant.id/faq/).

If you need help, contact us at [support@mlapi.ai](mailto:support@mlapi.ai).