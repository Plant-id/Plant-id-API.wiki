## Synchronous identification
```https://api.plant.id/v2/identify```

Send plant photos to our back end, wait for identification, and return the result.

### Request
Required parameters:
- **`images`** - list of one or more images of the plant you want to identify (images should be encoded as strings in Base64)

Optional parameters:
- `custom_id` - identifier you can set for your purpose
- `latitude` - geographic coordinate (float)
- `longitude` - geographic coordinate (float)
- `modifiers` - list of strings: 
    - `"crops_simple"`/`"crops_fast"` (default)/`"crops_medium"` - specify the speed & accuracy of the identification
    - `"similar_images"` - allow displaying of similar images -> **If you want to get similar images in the response, you must include item `similar_images` here.**
- `datetime` - timestamp in seconds (int)
- `identification_timeout` - timeout limit in seconds (int, default `20` second, max. `20` seconds) If the identification takes more than the given number of _seconds_, identification info without any suggestion is returned.
- `plant_language` - language code ([ISO 639-1](https://en.m.wikipedia.org/wiki/List_of_ISO_639-1_codes)) used for `plant_details` (default `"en"`)
- `plant_details` - list of strings, that determines which information about the plant (e.g. common names) will be included in the response, see [the list of available strings](https://github.com/Plant-id/Plant-id-API/wiki/Plant-details)

### Response
The result in the JSON format contains a list of suggestions of possible plant species (taxons). Each suggestion contains:
- `id` - id of the suggestion (you can use to [(un)confirm the suggestion](https://github.com/Plant-id/Plant-id-API/wiki/Confirm-or-unconfirm-our-suggestion))
- `plant_name` - name of the plant in our database
- `plant_details` - info you requested (if available), see [`plant_details` documentation](https://github.com/Plant-id/Plant-id-API/wiki/Plant-details)
- `probability` - certainty level that suggested plant is the one from the photo
- `confirmed` - confirmation status (bool)
- `similar-images` - list of representative images of the identified species carefully selected by the model, so it resembles the input image (Similar images are included in the result only if you add the value `similar_image` in the `modifiers` list in the request.), list contains dictionaries with image data (`id`, `similarity`, `url`, `url_small`)

If you do not get any suggestions in the response, you may still try to get the result later with the request [get_identification_result](https://github.com/Plant-id/Plant-id-API/wiki/Asynchronous-identification#get-identification-result).

#### Response example
```json
{
   "id": 1676083,
   "custom_id": "None",
   "meta_data": {
      "latitude": "None",
      "longitude": "None",
      "datetime": "2020-04-21"
      },
   "uploaded_datetime": 1587479434.75245,
   "finished_datetime": 1587479436.115493,
   "images": [
      {
         "file_name": "b984e5c86adc4a7b9592a6291e2ae264.jpg",
         "url": "https: //plant.id/media/images/b984e5c86adc4a7b9592a6291e2ae264.jpg"
      }
   ],
   "suggestions": [
      {
         "id": 11447935,
         "plant_name": "Taraxacum officinale",
         "plant_details": {
            "scientific_name": "Taraxacum officinale",
            "structured_name": {
               "genus": "taraxacum",
               "species": "officinale"
            },
            "common_names": [
               "Common dandelion",
               "Dandelion"
            ],
            "url": "http: //en.wikipedia.org/wiki/Taraxacum_officinale",
            "name_authority": "Taraxacum officinale F.H.Wigg.",
            "wiki_description": {
               "value": "Taraxacum officinale, the common dandelion is...",
               "citation": "http: //en.wikipedia.org/wiki/Taraxacum_officinale",
               "license_name": "CC BY-SA 3.0",
               "license_url": "https: //creativecommons.org/licenses/by-sa/3.0/"
            },
            "taxonomy": {
               "kingdom": "Plantae",
               "phylum": "Tracheophyta",
               "class": "Magnoliopsida",
               "order": "Asterales",
               "family": "Asteraceae",
               "genus": "Taraxacum"
            },
            "synonyms": [
               "Taraxacum kok-saghyz",
               "..."
            ]
         },
         "probability": 0.40959510325000664,
         "confirmed": false,
         "similar_images": [
            {
               "id": "d7066da4d2897d9cf9ef2fdcd51afb89",
               "similarity": 0.9362026169394976,
               "url": "https: //storage.googleapis.com/plant_id_images/similar_images/2019_05/images/Taraxacum officinale/d7066da4d2897d9cf9ef2fdcd51afb89.jpg",
               "url_small": "https: //storage.googleapis.com/plant_id_images/similar_images/2019_05/images/Taraxacum officinale/d7066da4d2897d9cf9ef2fdcd51afb89.small.jpg"
            },
            {"..."}
         ]
      },
      {"..."}
   ],
   "modifiers": [
      "crops_medium",
      "similar_images"
      ],
   "secret": "...",
   "fail_cause": "None",
   "countable": true
}
```