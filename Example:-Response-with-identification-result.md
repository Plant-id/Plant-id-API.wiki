The result in the JSON format contains a list of suggestions of possible plant species or genuses (taxons). Each suggestion contains:
- `id` - id of the suggestion (you can use to [(un)confirm the suggestion](https://github.com/flowerchecker/Plant-id-API/wiki/Confirm-or-unconfirm-our-suggestion))
- `plant_name` - the name of the plant in our database
- `plant_details` - info you requested (if available), see [`plant_details` documentation](https://github.com/flowerchecker/Plant-id-API/wiki/Plant-details)
- `disease_details` - info you requested (if available), see [`disease_details` documentation](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)
- `probability` - certainty level that suggested plant is the one from the photo
- `confirmed` - confirmation status (bool)
- `similar-images` - list of representative images of the identified species carefully selected by the model, so it resembles the input image (Similar images are included in the result only if you add the value `similar_image` in the `modifiers` list in the request.), the list contains dictionaries with image data (`id`, `similarity`, `url`, `url_small`)

In addition to species suggestions, a parameter `is_plant_probability` is also available. It expresses the probability if there is a plant in the photo. Can be used, for example, to filter irrelevant photos.

```json
{
   "id":22062232,
   "custom_id":null,
   "meta_data":{
      "latitude":null,
      "longitude":null,
      "date":"2021-06-28",
      "datetime":"2021-06-28"
   },
   "uploaded_datetime":1624881923.496076,
   "finished_datetime":1624881924.130878,
   "images":[
      {
         "file_name":"757562b36f1942209d4c96720967dfe8.jpg",
         "url":"https://plant.id/media/images/757562b36f1942209d4c96720967dfe8.jpg"
      }
   ],
   "suggestions":[
      {
         "id":148452111,
         "plant_name":"Taraxacum officinale",
         "plant_details":{
            "common_names":[
               "common dandelion"
            ],
            "edible_parts":[
               "flowers",
               "leaves"
            ],
            "propagation_methods":[
               "division",
               "seeds"
            ],
            "synonyms":[
               "Chondrilla taraxacum",
               "Leontodon taraxacum",
               "Leontodon taraxacum var. vulgare",
               "Leontodon vulgaris",
               "Taraxacum dens-leonis",
               "Taraxacum officinale subsp. vulgare",
               "Taraxacum palustre var. vulgare",
               "Taraxacum taraxacum",
               "Taraxacum vulgare"
            ],
            "taxonomy":{
               "class":"Magnoliopsida",
               "family":"Asteraceae",
               "genus":"Taraxacum",
               "kingdom":"Plantae",
               "order":"Asterales",
               "phylum":"Magnoliophyta"
            },
            "url":"https://en.wikipedia.org/wiki/Taraxacum_officinale",
            "wiki_description":{
               "value":"Taraxacum officinale, the common dandelion (often simply called \"dandelion\"), is a flowering herbaceous...",
               "citation":"https://en.wikipedia.org/wiki/Taraxacum_officinale",
               "license_name":"CC BY-SA 3.0",
               "license_url":"https://creativecommons.org/licenses/by-sa/3.0/"
            },
            "wiki_image":{
               "value":"https://plant-id.ams3.cdn.digitaloceanspaces.com/plant_id_knowledge_base/d37/062a97f6b6674babcf5e0c6d154ef.jpg",
               "citation":"P\u00f6ll\u00f6",
               "license_name":"CC BY 3.0",
               "license_url":"https://creativecommons.org/licenses/by/3.0/"
            },
            "scientific_name":"Taraxacum officinale",
            "structured_name":{
               "genus":"taraxacum",
               "species":"officinale"
            }
         },
         "probability":0.8093659420386023,
         "confirmed":false,
         "similar_images":[
            {
               "id":"4be03de02e22a9a9c834052eb0eb39bb",
               "similarity":0.6665844130453076,
               "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/4be/03de02e22a9a9c834052eb0eb39bb.jpg",
               "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/4be/03de02e22a9a9c834052eb0eb39bb.small.jpg"
            },
            {
               "id":"fd921e3d368b2135c1e480bcda448e25",
               "similarity":0.38957578260133574,
               "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/fd9/21e3d368b2135c1e480bcda448e25.jpg",
               "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/fd9/21e3d368b2135c1e480bcda448e25.small.jpg"
            }
         ]
      },
      {
         "id":148452112,
         "plant_name":"Taraxacum erythrospermum",
         "plant_details":{
            "common_names":[
               "red-seeded dandelion"
            ],
            "edible_parts":[
               "flowers",
               "leaves"
            ],
            "propagation_methods":null,
            "synonyms":[
               "Leontodon erythrospermum",
               "Leontodon erythrospermus",
               "Leontodon laevigatus",
               "Leontodon taraxacum var. laevigatus",
               "Taraxacum austriacum",
               "Taraxacum austriacum var. denubium",
               "Taraxacum austriacum var. punctatum",
               "Taraxacum laevigatum",
               "Taraxacum laevigatum f. scapifolium",
               "Taraxacum laevigatum var. erythrospermum",
               "Taraxacum officinale var. erythrospermum",
               "Taraxacum officinale var. laevigatum",
               "Taraxacum punctatum",
               "Taraxacum scanicum",
               "Taraxacum taraxacum var. laevigatum",
               "Taraxacum tauricum"
            ],
            "taxonomy":{
               "class":"Magnoliopsida",
               "family":"Asteraceae",
               "genus":"Taraxacum",
               "kingdom":"Plantae",
               "order":"Asterales",
               "phylum":"Magnoliophyta"
            },
            "url":"https://en.wikipedia.org/wiki/Taraxacum_erythrospermum",
            "wiki_description":{
               "value":"Taraxacum erythrospermum, known by the common name red-seeded dandelion, is a species of dandelion...",
               "citation":"https://en.wikipedia.org/wiki/Taraxacum_erythrospermum",
               "license_name":"CC BY-SA 3.0",
               "license_url":"https://creativecommons.org/licenses/by-sa/3.0/"
            },
            "wiki_image":{
               "value":"https://plant-id.ams3.cdn.digitaloceanspaces.com/plant_id_knowledge_base/7a3/66bd7182b8273ae74952311d55f84.jpg",
               "citation":"Javier martin",
               "license_name":"CC0",
               "license_url":"https://creativecommons.org/publicdomain/zero/1.0/"
            },
            "scientific_name":"Taraxacum erythrospermum",
            "structured_name":{
               "genus":"taraxacum",
               "species":"erythrospermum"
            }
         },
         "probability":0.11519229401471831,
         "confirmed":false,
         "similar_images":[
            {
               "id":"5fda47388d59246a34107f83de074229",
               "similarity":0.8107533517457877,
               "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/5fd/a47388d59246a34107f83de074229.jpg",
               "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/5fd/a47388d59246a34107f83de074229.small.jpg",
               "citation":"Ueli Schmid",
               "license_name":"CC BY-SA 4.0",
               "license_url":"https://creativecommons.org/licenses/by-sa/4.0/"
            },
            {
               "id":"0122dbe429a419f9f661f9caabd39837",
               "similarity":0.47305731789173033,
               "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/012/2dbe429a419f9f661f9caabd39837.jpg",
               "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/012/2dbe429a419f9f661f9caabd39837.small.jpg",
               "citation":"Spencer",
               "license_name":"CC BY 4.0",
               "license_url":"https://creativecommons.org/licenses/by/4.0/"
            }
         ]
      },
      {
         "id":148452113,
         "plant_name":"Taraxacum",
         "plant_details":{
            "common_names":[
               "dandelions"
            ],
            "edible_parts":null,
            "propagation_methods":null,
            "synonyms":[
               "Caramanica"
            ],
            "taxonomy":{
               "class":"Magnoliopsida",
               "family":"Asteraceae",
               "genus":"Taraxacum",
               "kingdom":"Plantae",
               "order":"Asterales",
               "phylum":"Magnoliophyta"
            },
            "url":"https://en.wikipedia.org/wiki/Taraxacum",
            "wiki_description":{
               "value":"Taraxacum () is a large genus of flowering plants in the family Asteraceae, which consists of...",
               "citation":"https://en.wikipedia.org/wiki/Taraxacum",
               "license_name":"CC BY-SA 3.0",
               "license_url":"https://creativecommons.org/licenses/by-sa/3.0/"
            },
            "wiki_image":{
               "value":"https://plant-id.ams3.cdn.digitaloceanspaces.com/plant_id_knowledge_base/37f/92474e8947a99aa68e44a62115bfb.jpg",
               "citation":"Markus Bernet",
               "license_name":"CC BY-SA 2.0",
               "license_url":"https://creativecommons.org/licenses/by-sa/2.0/"
            },
            "scientific_name":"Taraxacum",
            "structured_name":{
               "genus":"taraxacum"
            }
         },
         "probability":0.02598454748305346,
         "confirmed":false,
         "similar_images":[
            {
               "id":"af773b4e5b50f1a8285ade5fb34d3468",
               "similarity":0.7365460851577837,
               "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/af7/73b4e5b50f1a8285ade5fb34d3468.jpg",
               "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/af7/73b4e5b50f1a8285ade5fb34d3468.small.jpg"
            },
            {
               "id":"66f444eca0c1c53e788fefbe965c371e",
               "similarity":0.6438476565933042,
               "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/66f/444eca0c1c53e788fefbe965c371e.jpg",
               "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/20210309.efnB4/images/66f/444eca0c1c53e788fefbe965c371e.small.jpg"
            }
         ]
      }
   ],
   "modifiers":[
      "crops_medium",
      "similar_images",
      "health_all"
   ],
   "secret":"...",
   "fail_cause":null,
   "countable":true,
   "feedback":null,
   "is_plant_probability":0.9976788443333332,
   "is_plant":true,
   "health_assessment":{
      "is_healthy_probability":0.00021094099999996452,
      "is_healthy":false,
      "diseases":[
         {
            "classification":[],
            "entity_id":456,
            "name":"Abiotic",
            "probability":0.6114354365801562,
            "disease_details":{
               "common_names":["abiotic disorder", "physiological plant disorder"],
               "url":"https://en.wikipedia.org/wiki/Physiological_plant_disorder",
               "description":"Abiotic disorders are not induced by living organisms but by unsuitable environmental conditions, such as drought stress, freeze injury, nutrient deficiency, or improper watering or planting conditions.",
               "classification":[],
               "name":"abiotic"
            },
            "similar_images":[
               {
                  "id":"bb4b9632432c48118d07bc984f958e70",
                  "similarity":0.38302183330692746,
                  "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/bb4/b9632432c48118d07bc984f958e70.jpg",
                  "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/bb4/b9632432c48118d07bc984f958e70.small.jpg"
               },
               {
                  "id":"7dfe6a23c11f466fb3a8d8c3fa7ec88a",
                  "similarity":0.37183201856503256,
                  "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/7df/e6a23c11f466fb3a8d8c3fa7ec88a.jpg",
                  "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/7df/e6a23c11f466fb3a8d8c3fa7ec88a.small.jpg"
               }
            ]
         },
         {
            "classification":["Abiotic", "Water-related issue"],
            "entity_id":907,
            "name":"Water deficiency",
            "probability":0.5361948279537979,
            "disease_details":{
               "common_names":["drought"],
               "url":"https://www.missouribotanicalgarden.org/gardens-gardening/your-garden/help-for-the-home-gardener/advice-tips-resources/pests-and-problems/environmental/drought.aspx",
               "description":"Water deficiency is similar in its symptoms to over-watering and it is important to identify the cause. Symptoms include slow growth, wilting, discolored leaves and flowers, burning on edges of leaves. The affected plant can also suffer from disrupted nutrient uptake.",
               "classification":["abiotic", "water-related issue"],
               "name":"water deficiency"
            },
            "similar_images":[
               {
                  "id":"294d2b7d5ed2429f9b0fcd27ddc04e39",
                  "similarity":0.38147697204387565,
                  "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/294/d2b7d5ed2429f9b0fcd27ddc04e39.jpg",
                  "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/294/d2b7d5ed2429f9b0fcd27ddc04e39.small.jpg"
               },
               {
                  "id":"646bc50b9c3e42d2a0982f52496c6a8a",
                  "similarity":0.35747052366776955,
                  "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/646/bc50b9c3e42d2a0982f52496c6a8a.jpg",
                  "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/646/bc50b9c3e42d2a0982f52496c6a8a.small.jpg"
               }
            ]
         },
         {
            "classification":["Abiotic"],
            "entity_id":941,
            "name":"Water-related issue",
            "probability":0.4993904997761782,
            "disease_details":{
               "common_names":null,
               "url":"https://en.wikipedia.org/wiki/Houseplant_care#Water_requirement",
               "description":"Water-related abiotic issues refer to abiotic stresses caused by inadequate watering, including water excess, uneven watering, and water deficiency.",
               "classification":["abiotic"],
               "name":"water-related issue"
            }
            "similar_images":[
               {
                  "id":"7f1b7a2caa7148d0945f06f7440f7d67",
                  "similarity":0.39691319990649643,
                  "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/7f1/b7a2caa7148d0945f06f7440f7d67.jpg",
                  "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/7f1/b7a2caa7148d0945f06f7440f7d67.small.jpg"
               },
               {
                  "id":"8c007dd487ef4faeaca5128afbe00a7e",
                  "similarity":0.3482401716908786,
                  "url":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/8c0/07dd487ef4faeaca5128afbe00a7e.jpg",
                  "url_small":"https://plant-id.ams3.cdn.digitaloceanspaces.com/similar_images/images/8c0/07dd487ef4faeaca5128afbe00a7e.small.jpg"
               }
            ]
         }
      ],
      "diseases_simple": [
         {
            "name": "Abiotic",
            "probability": 0.9338500755999999
         },
         {
            "name": "Animalia",
            "probability": 0.042967240306
         }
      ]
   }
}
```