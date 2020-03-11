## Send for identification
```https://api.plant.id/v2/enqueue_identification```

Send photos for identification (and retrieve the result later with another request).

### Request
Send POST request to `https://api.plant.id/v2/enqueue_identification`. Set `Content-Type` to `"application/json"` in headers (or you can use `multipart/form-data`). Include the following key in the `param` json:
- **`images`** - one ore more images of the plant you want to identify (string - base64 or a file)

Optional keys:
- `api_key`- your [API key](https://web.plant.id/plant-identification-api/) (if you are [authenticating with parameter](https://github.com/Plant-id/Plant-id-API/wiki/Authentication#passing-a-parameter-in-posted-data))
- `custom_id` - identifier you can set for your purpose
- `callback_url` - URL where we POST results after identification is completed
- `latitude` - geographic coordinate (float)
- `longitude` - geographic coordinate (float)
- `modifiers` - list of strings: 
    - `"crops_simple"`/`"crops_fast"` (default)/`"crops_medium"` - specify the speed & accuracy of the identification
    - `"similar_images"` - allow displaying of similar images -> **If you want to get similar images in the response, you must include item `similar_images` here.**
- `datetime` - timestamp in seconds (int)

### Response
`ID` of the identification. Use it to get the identification result with one of the following requests.

## Get identification result
```https://api.plant.id/v2/get_identification_result/ID```

```https://api.plant.id/v2/get_identification_result/custom_id/CUSTOM_ID```

Check whether identification with given `ID` (or your `CUSTOM_ID`) has been already proceeded and return its result.

### Request
Send POST request to one of the end points above. Set `Content-Type` to `"application/json"` in headers (or you can use `multipart/form-data`). You can include following keys in the `param` json:

- `api_key`- your [API key](https://web.plant.id/plant-identification-api/) (if you are [authenticating with parameter](https://github.com/Plant-id/Plant-id-API/wiki/Authentication#passing-a-parameter-in-posted-data))
- `plant_language` - language code ([ISO 639-1](https://en.m.wikipedia.org/wiki/List_of_ISO_639-1_codes)) used for `plant_details` (default `"en"`)
- `plant_details` - list of strings, which determines which information about the plant will be included in the response (if the data is available)
    - `"common_names"` - list of common names of the plant in the language specified in `plant_language`
    - `"url"` - link to page with the plant profile (usually Wikipedia)
    - `"name_authority"` - scientific name of the plant
    - `"wiki_description"` - description of the plant from Wikipedia with source URL and license
    - `"taxonomy"` - dictionary with the plant taxonomy

If you want to get the results of more identifications, use following end point:
```https://api.plant.id/v2/get_identification_result/multiple```
and specify at least one of the following keys:

- `ids` - list of ids provided by the identification response
- `custom_ids` - list of ids provided by you in the identification request