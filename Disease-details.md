There is a list of additional information about plant diseases you can get in the response of the `\identify` or `\get_identification_result` request.
To get specific information, include strings listed below in the list of `disease_details` parameters.

So if you want to get, for example, *common names*, *description* and *URL* of the suggested plant diseases, this should be in your request: `"disease_details": ["common_names", "url", "description"]`.

All provided details will be in English. If you are interested in another specific language, let us know at [support@plant.id](mailto:support@plant.id).

Be aware, that **not every disease has all details available**!

**Plant.id API provide following plant details:**
* [Cause](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#cause) 🆕
* [Common names](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#common-names)
* [Classification](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#classification)
* [Description](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#description-from-wikipedia)
* [Language](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#language) 🆕
* [Local name](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#local-name) 🆕
* [Treatment](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#treatment) 
* [URL](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details#url)

## Cause
`"disease_details": ["cause"]`

The response contains a string with a scientific name of the cause of the disease. 

Output example:
```JSON
"cause": "Thysanoptera",
```
## Common names
`"disease_details": ["common_names"]`

The response contains a list of strings with common names of the disease.

Output example:
```JSON
"common_names": ["abiotic disorder", "physiological plant disorder"],
```

## Classification
`"disease_details": ["classification"]`

The response contains a list of strings with parental classes in the hierarchy of the problem, sorted from the most general to the most specific.

Output example:
```JSON
"classification": ["Animalia", "Arachnida"]
```

## Description
`"disease_details": ["description"]`

The response contains a string with the disease description.

Output example:
```JSON
"description": "Abiotic disorders are not induced by living organisms but by unsuitable environmental conditions, such as drought stress, freeze injury, nutrient deficiency, or improper watering or planting conditions."
```
## Language
Each response contains a string with a language code. The default language is English.

Output example:
```JSON
 "language":"en"
```
## Local name
Each response contains a string with a localized name. The default language is English.

Output example:
```JSON
"local_name":"water-related issue"
```

## Treatment
`"disease_details": ["treatment"]`

The response contains a JSON structure with the biological treatments, chemical treatments, and prevention for every disease suggestion. 

There is data for every disease in our database, but sometimes there are just no possible treatments, there is always at least one tip in the prevention category.

Output example:
```JSON
"treatment":{
    "biological":[
         "If possible ...",
         "Apply ecological..."
         ],
     "chemical":[
         "If necessary, apply..."
         ],
     "prevention":[
         "Use resistant species...",
         "Avoid...",
         "Improve...",
         "Avoid prolonged wetting...",
         "Rotate crops...",
         "Disinfect the tools and..."
     ]
},
```

## URL
`"disease_details": ["url"]`

The response contains a string with the link to the page with the plant profile (usually Wikipedia or Google).

Output example:
```JSON
"url": "https://en.wikipedia.org/wiki/Physiological_plant_disorder"
```
