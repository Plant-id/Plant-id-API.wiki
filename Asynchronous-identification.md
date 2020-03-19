## Send photos for identification
```https://api.plant.id/v2/enqueue_identification```

Send photos for identification and retrieve the result later with another request.

### Request
Required parameters:
- **`images`** - list of one or more images of the plant you want to identify (images should be encoded as strings in Base64)

Optional parameters:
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

Optional parameters:
- `plant_language` - language code ([ISO 639-1](https://en.m.wikipedia.org/wiki/List_of_ISO_639-1_codes)) used for `plant_details` (default `"en"`)
- `plant_details` - list of strings, that determines which information about the plant (e.g. common names) will be included in the response, see [the list of available strings](https://github.com/Plant-id/Plant-id-API/wiki/Plant-details)

## Get multiple identifications result

```https://api.plant.id/v2/get_identification_result/multiple```

Get results of more identifications at once.

Specify at least one of the following parameters:
- `ids` - list of ids provided by the identification response
- `custom_ids` - list of ids provided by you in the identification request