# Get identification result
```https://api.plant.id/v2/get_identification_result/ID```

```https://api.plant.id/v2/get_identification_result/custom_id/CUSTOM_ID```

Get the result of already processed identification with given `ID` (or your `CUSTOM_ID`).

## Request
Request method:
- POST

Optional parameters:
- `plant_language` - language code ([ISO 639-1](https://en.m.wikipedia.org/wiki/List_of_ISO_639-1_codes)) used for `plant_details` (default `"en"`)
- `plant_languages` - list of up to 3 language codes ([ISO 639-1](https://en.m.wikipedia.org/wiki/List_of_ISO_639-1_codes)) used for language-dependent `plant_details` (do not combine with the parameter `plant_language`) When used the respective fields in the response will turn into dictionaries with the language code as a key.
- `plant_details` - list of strings, that determines which information about the plant (e.g. common names) will be included in the response, see [the list of available strings](https://github.com/flowerchecker/Plant-id-API/wiki/Plant-details)
- `disease_details` - list of strings, that determines which information about the plant diseases (e.g. description) will be included in the response, see [the list of available disease details](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)

## Response
[Species identification JSON response example](https://github.com/flowerchecker/Plant-id-API/wiki/Example:-Response-with-identification-result).

[Diseases identification JSON response example](https://github.com/flowerchecker/Plant-id-API/wiki/Plant-Health-Assessment#response).

# Get multiple identifications result
```https://api.plant.id/v2/get_identification_result/multiple```

Get results of more identifications at once.

Request method:
- POST

Specify at least one of the following parameters:
- `ids` - list of ids provided by the identification response
- `custom_ids` - list of ids provided by you in the identification request