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
In this format images are decoded as base64 strings. As alternative you can send your data with Content-Type `multipart/form-data`. In that case, images are send as files and your parameters as JSON string in the field `data`.

## Authentication

For authentication you need personal `api_key` ([request one here](https://web.plant.id/api-access-request/)).

The easiest way how to authenticate is to include `Api-Key` header with your `api_key`. 
For more authentication methods see [Authentication](https://github.com/flowerchecker/Plant-id-API/wiki/Authentication).

## API requests

There are two options how to send identification request - synchronously or asynchronously. 

[Synchronous identification](https://github.com/flowerchecker/Plant-id-API/wiki/Synchronous-identification)

[Asynchronous identification](https://github.com/flowerchecker/Plant-id-API/wiki/Asynchronous-identification)

[Usage info](https://github.com/flowerchecker/Plant-id-API/wiki/Usage-info)

[Delete identification](https://github.com/flowerchecker/Plant-id-API/wiki/Delete-identification)

[(Un)confirm suggestion](https://github.com/flowerchecker/Plant-id-API/wiki/Confirm-or-unconfirm-our-suggestion)

## Features
[Plant Details](https://github.com/flowerchecker/Plant-id-API/wiki/Plant-details)

[Modifiers](https://github.com/flowerchecker/Plant-id-API/wiki/Modifiers)

[Similar Images](https://github.com/flowerchecker/Plant-id-API/wiki/Modifiers#similar-images)

[Health Assessment](https://github.com/flowerchecker/Plant-id-API/wiki/Plant.id-Health-Assessment)

[Disease Details](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)

## API response example
The result is in the JSON format. See the [example response](https://github.com/flowerchecker/Plant-id-API/wiki/Example:-Response-with-identification-result).

## Usage examples
- [Python example - synchronous](https://github.com/flowerchecker/Plant-id-API/blob/master/python/sync_identification_example.py)
- [Python example - asynchronous](https://github.com/flowerchecker/Plant-id-API/blob/master/python/async_identification_example.py)
- [Java example](https://github.com/flowerchecker/Plant-id-API/tree/master/java)
- [JavaScript example](https://github.com/flowerchecker/Plant-id-API/blob/master/javascript/sync_identification_example.html)
- [node.js example](https://github.com/flowerchecker/Plant-id-API/tree/master/node)
- [PHP example](https://github.com/flowerchecker/Plant-id-API/blob/master/php/sync_identification_example.php)
- [Rust example](https://github.com/flowerchecker/Plant-id-API/tree/master/rust/async)

## Online support
See our [FAQ](https://web.plant.id/faq/).

If you need help, contact us at [support@plant.id](mailto:support@plant.id).

---

[API v1 documentation \[DEPRECATED\]](https://github.com/flowerchecker/Plant-id-API/wiki/API-v1-documentation-%5BDEPRECATED%5D)