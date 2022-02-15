_Send ill plant photos to our back end, and get the JSON result with diseases suggestions._

# Request

Endpoint:
- ```https://api.plant.id/v2/health_assessment```

Request method:
- POST

Required parameters:
- **`images`** - **a list** of one or more images of the plant you want to identify (images should be encoded as strings in [Base64](https://en.wikipedia.org/wiki/Base64))

Optional parameters:
- `latitude` - geographic coordinate (float) - increases the identification accuracy
- `longitude` - geographic coordinate (float) - increases the identification accuracy
- `modifiers` -  list of strings, that influences the identification process and results (speed, accuracy, response content), see [the list of available modifiers](https://github.com/flowerchecker/Plant-id-API/wiki/Modifiers)
- `disease_details` - list of strings, that determines which information about the plant diseases (e.g. description) will be included in the response, see [the list of available disease details](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)
- `custom_id` - identifier you can set for your purpose (int)
- `datetime` - timestamp in seconds (int)
- `identification_timeout` - timeout limit in seconds (int, default `20` second, max. `20` seconds) If the identification takes more than the given number of _seconds_, identification info without any suggestion is returned.

See the request examples in different programming languages in [our repository](https://github.com/flowerchecker/Plant-id-API).

# Response
See the **[JSON response example](https://github.com/flowerchecker/Plant-id-API/wiki/Example:-Response-with-identification-result).**