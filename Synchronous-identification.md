## Synchronous identification
```https://api.plant.id/v2/identify```

Send plant photos to our back end, wait for identification, and return the result.

### Request
Required parameters:
- **`images`** - **a list** of one or more images of the plant you want to identify (images should be encoded as strings in Base64)

Optional parameters:
- `custom_id` - identifier you can set for your purpose (int)
- `latitude` - geographic coordinate (float)
- `longitude` - geographic coordinate (float)
- `modifiers` - list of strings:
    - specify the speed & accuracy of the identification with one of the following modifiers:
        - `"crops_fast"` - default
        - `"crops_simple"` - faster with lower accuracy
        - `"crops_medium"` - slower with higher accuracy
    - `"similar_images"` - allow displaying of similar images -> **If you want to get similar images in the response, you must include item `similar_images` here.**
    - get [Plant Health Assessment info](https://github.com/Plant-id/Plant-id-API/wiki/Plant.id-Health-Assessment):
        - `"health_all"` - get plant health assessment (costs 1 extra credit), more info about [Health Assesment](https://github.com/Plant-id/Plant-id-API/wiki/Plant.id-Health-Assessment)
        - `"health_auto"` - get plant health assessment only if the plant is not healthy (costs 1 extra credit when the plant is not healthy), more info about [Health Assesment](https://github.com/Plant-id/Plant-id-API/wiki/Plant.id-Health-Assessment)
        - `"health_probability"` - get probability (both % and bool) whether the plant looks healthy, more info about [Health Assesment](https://github.com/Plant-id/Plant-id-API/wiki/Plant.id-Health-Assessment)
- `datetime` - timestamp in seconds (int)
- `identification_timeout` - timeout limit in seconds (int, default `20` second, max. `20` seconds) If the identification takes more than the given number of _seconds_, identification info without any suggestion is returned.
- `plant_language` - language code ([ISO 639-1](https://en.m.wikipedia.org/wiki/List_of_ISO_639-1_codes)) used for language-dependent `plant_details` (default `"en"`)
- `plant_languages` - list of up to 3 language codes ([ISO 639-1](https://en.m.wikipedia.org/wiki/List_of_ISO_639-1_codes)) used for language-dependent `plant_details` (do not combine with the parameter `plant_language`) When used the respective fields in the response will turn into dictionaries with the language code as a key.
- `plant_details` - list of strings, that determines which information about the plant (e.g. common names) will be included in the response, see [the list of available strings](https://github.com/Plant-id/Plant-id-API/wiki/Plant-details)

See the request examples in different programming languages in [our repository](https://github.com/Plant-id/Plant-id-API).

### Response
The result in the JSON format contains a list of suggestions of possible plant species or genuses (taxons). Each suggestion contains:
- `id` - id of the suggestion (you can use to [(un)confirm the suggestion](https://github.com/Plant-id/Plant-id-API/wiki/Confirm-or-unconfirm-our-suggestion))
- `plant_name` - name of the plant in our database
- `plant_details` - info you requested (if available), see [`plant_details` documentation](https://github.com/Plant-id/Plant-id-API/wiki/Plant-details)
- `probability` - certainty level that suggested plant is the one from the photo
- `confirmed` - confirmation status (bool)
- `similar-images` - list of representative images of the identified species carefully selected by the model, so it resembles the input image (Similar images are included in the result only if you add the value `similar_image` in the `modifiers` list in the request.), list contains dictionaries with image data (`id`, `similarity`, `url`, `url_small`) and license data (`license_name`, `license_url`, `citation`) if citation for representative image is needed.

In addition to species suggestions,  fields `is_plant` and `is_plant_probability` are also available. `is_plant = false` indicates that sent images contain no plant and `is_plant_probability` gives more detailed information and it expresses the probability if there is a plant in the photo. These fields can be used, for example, to filter irrelevant photos.

If you do not get any suggestions in the response, you may still try to get the result later with the request [get_identification_result](https://github.com/Plant-id/Plant-id-API/wiki/Asynchronous-identification#get-identification-result).

See the **[response example](https://github.com/Plant-id/Plant-id-API/wiki/Example:-Response-with-identification-result).**