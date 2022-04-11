The result in the JSON format contains information about the health status of the plant and a list of suggestions of possible diseases. Each suggestion contains:
- `entity_id` - a unique identifier for each disease that will not change over time
- `name` -  the name of the disease in our database (Latin or English)
- `probability` - certainty level that the suggested disease is in the picture
- `redundant` - a boolean value indicating that the class can be discarded when the difference between the predicted `probability` of parent (higher in the hierarchy) and child class (lower in the hierarchy) is insignificant
- `similar_images` - a list of representative images of the identified disease carefully selected by the model so it resembles the input image ([Similar images](https://github.com/flowerchecker/Plant-id-API/wiki/Modifiers#similar-images) are included in the result only if you add the value `similar_image` in the `modifiers` list in the request.), the list contains dictionaries with image data (`id`, `similarity`, `url`, `url_small`)
- `disease_details` -  info you requested (if available) about suggested diseases, see [Disease details documentation page](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)

The information about health status contains `is_healthy_probability` (the probability that the plant has a disease) and a boolean attribute `is_healthy`, suggesting whether the plant is healthy or sick.

```JSON
{
   "id":38789359,
   "custom_id":null,
   "meta_data":{
      "latitude":null,
      "longitude":null,
      "date":"2022-03-14",
      "datetime":"2022-03-14"
   },
   "uploaded_datetime":1647268218.186243,
   "finished_datetime":1647268218.660403,
   "images":[
      {
         "file_name":"aed906825e0946e4896b87adecc2f7fb.jpg",
         "url":"https://plant.id/media/images/aed906825e0946e4896b87adecc2f7fb.jpg"
      }
   ],
   "modifiers":[
      "disease_similar_images",
      "health_only"
   ],
   "secret":"xsS...EFw",
   "fail_cause":null,
   "countable":true,
   "feedback":null,
   "is_plant_probability":0.999582946,
   "is_plant":true,
   "health_assessment":{
      "is_healthy_probability":0.0002577900000000355,
      "is_healthy":false,
      "diseases":[
         {
            "entity_id":456,
            "name":"Abiotic",
            "probability":0.979583561,
            "redundant":true,
            "similar_images":[
               {
                  "id":"a1dcc20392374012b5b9ab846f380b32",
                  "similarity":0.4458144854642075,
                  "url":"https://plant...80b32.jpg",
                  "url_small":"https://plant...80b32.small.jpg"
               },
               {
                  "id":"a541f025ab0c4b0c9ee51d6366bed54c",
                  "similarity":0.42952132653098973,
                  "url":"https://plant...ed54c.jpg",
                  "url_small":"https://plant...ed54c.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  
               ],
               "common_names":[
                  "abiotic disorder",
                  "physiological plant disorder"
               ],
               "description":"Abiotic disorders are not...",
               "treatment":{
                  "prevention":[
                     "Choose a...",
                     "Grow plantsl...",
                     "Grow less..."
                  ]
               },
               "url":"https://en.wikipedia.org/wiki/Physiological_plant_disorder",
               "local_name":"abiotic"
            }
         },
         {
            "entity_id":801,
            "name":"Nutrient deficiency",
            "probability":0.812425435,
            "redundant":false,
            "similar_images":[
               {
                  "id":"934d2252e7484b98a3a5e3b25ad96a49",
                  "similarity":0.464557864462437,
                  "url":"https://plant...96a49.jpg",
                  "url_small":"https://plant...96a49.small.jpg"
               },
               {
                  "id":"a1dcc20392374012b5b9ab846f380b32",
                  "similarity":0.4458144854642075,
                  "url":"https://plant...80b32.jpg",
                  "url_small":"https://plant...80b32.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "abiotic",
                  "nutrient-related issue"
               ],
               "common_names":null,
               "description":"Nutrient deficiency is caused...",
               "treatment":{
                  "biological":[
                     "Add manure or compost to the soil.",
                     "Replant the...",
                  ],
                  "chemical":[
                     "Apply missing...",
                     "Apply missing...",
                  ],
                  "prevention":[
                     "Supply missing nutrients regularly.",
                     "Change the soil regularly.",
                     "Choose suitable...",
                  ]
               },
               "url":"https://www.missouribotanicalgarden.org/gardens-gardening/your-garden/help-for-the-home-gardener/advice-tips-resources/pests-and-problems/environmental/nutrients.aspx",
               "local_name":"nutrient deficiency"
            }
         },
         {
            "entity_id":941,
            "name":"Water-related issue",
            "probability":0.796617925,
            "redundant":true,
            "similar_images":[
               {
                  "id":"7552ee172791413db8d6c38035dc9361",
                  "similarity":0.45343005805006226,
                  "url":"https://plant...c9361.jpg",
                  "url_small":"https://plant...c9361.small.jpg"
               },
               {
                  "id":"16737a70df0f40ac9b7ba1e6a395dac7",
                  "similarity":0.442870116260756,
                  "url":"https://plant...5dac7.jpg",
                  "url_small":"https://plant...5dac7.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "abiotic"
               ],
               "common_names":null,
               "description":"Water-related abiotic issues...",
               "treatment":{
                  "biological":[
                     "Maintain...",
                     "Replant the...",
                     "Select appropriate...",
                     "Temporarily move..."
                  ],
                  "prevention":[
                     "Avoid...",
                     "Grow less..."
                  ]
               },
               "url":"https://en.wikipedia.org/wiki/Houseplant_care#Water_requirement",
               "local_name":"water-related issue"
            }
         },
         {
            "entity_id":899,
            "name":"Water excess and/or uneven watering",
            "probability":0.731636703,
            "redundant":false,
            "similar_images":[
               {
                  "id":"6ce6be0a33e9481786f4c402ae59ea32",
                  "similarity":0.45049937422763514,
                  "url":"https://plant...9ea32.jpg",
                  "url_small":"https://plant...9ea32.small.jpg"
               },
               {
                  "id":"241c797be2fc4b29ab1a84de5e45b6cf",
                  "similarity":0.44108133128982185,
                  "url":"https://plant...5b6cf.jpg",
                  "url_small":"https://plant...5b6cf.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "abiotic",
                  "water-related issue"
               ],
               "common_names":[
                  "overwatering"
               ],
               "description":"Water excess and/or...",
               "treatment":{
                  "biological":[
                     "Maintain...",
                     "Select appropriate...",
                     "Temporarily move..."
                  ],
                  "prevention":[
                     "Improve...",
                     "Avoid...",
                     "Grow less..."
                  ]
               },
               "url":"https://www.missouribotanicalgarden.org/gardens-gardening/your-garden/help-for-the-home-gardener/advice-tips-resources/pests-and-problems/environmental/overwatering.aspx",
               "local_name":"water excess or uneven watering"
            }
         },
         {
            "entity_id":907,
            "name":"Water deficiency",
            "probability":0.0486134328,
            "redundant":false,
            "similar_images":[
               {
                  "id":"e952f5de2a1e4173acf0f837b67cc0cc",
                  "similarity":0.419370111314329,
                  "url":"https://plant...cc0cc.jpg",
                  "url_small":"https://plant...cc0cc.small.jpg"
               },
               {
                  "id":"4e42e11bc28a4ab29f07c49bee8218f2",
                  "similarity":0.4057005420387642,
                  "url":"https://plant...218f2.jpg",
                  "url_small":"https://plant...218f2.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "abiotic",
                  "water-related issue"
               ],
               "common_names":[
                  "drought"
               ],
               "description":"Water deficiency is similar...",
               "treatment":{
                  "biological":[
                     "Maintain suitable...",
                     "For potted...",
                     "Replant the...",
                     "Temporarily move the plant..."
                  ],
                  "chemical":[
                     "You may apply..."
                  ],
                  "prevention":[
                     "Mulch plants...",
                     "Replant...",
                     "Grow more..."
                  ]
               },
               "url":"https://www.missouribotanicalgarden.org/gardens-gardening/your-garden/help-for-the-home-gardener/advice-tips-resources/pests-and-problems/environmental/drought.aspx",
               "local_name":"water deficiency"
            }
         },
         {
            "entity_id":942,
            "name":"Light-related issue",
            "probability":0.0469417125,
            "redundant":true,
            "similar_images":[
               {
                  "id":"029eb8067b8e4d0fb596eccff65ba2d2",
                  "similarity":0.50554465035443,
                  "url":"https://plant...ba2d2.jpg",
                  "url_small":"https://plant...ba2d2.small.jpg"
               },
               {
                  "id":"0998327a5d32486695ecc11ffbdaaa20",
                  "similarity":0.42036111589662106,
                  "url":"https://plant...aaa20.jpg",
                  "url_small":"https://plant...aaa20.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "abiotic"
               ],
               "common_names":null,
               "description":"A light-related issue...",
               "treatment":{
                  "biological":[
                     "Provide the..."
                  ],
                  "prevention":[
                     "Grow less..."
                  ]
               },
               "url":"https://en.wikipedia.org/wiki/Grow_light#Light_requirements_of_plants",
               "local_name":"light-related issue"
            }
         },
         {
            "entity_id":835,
            "name":"Sunburn",
            "probability":0.0348872133,
            "redundant":false,
            "similar_images":[
               {
                  "id":"029eb8067b8e4d0fb596eccff65ba2d2",
                  "similarity":0.5055446503544307,
                  "url":"https://plant...ba2d2.jpg",
                  "url_small":"https://plant...ba2d2.small.jpg"
               },
               {
                  "id":"915704efc1984ffa9113f01a439c6b10",
                  "similarity":0.481344256537652,
                  "url":"https://plant...c6b10.jpg",
                  "url_small":"https://plant...c6b10.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "abiotic",
                  "light-related issue"
               ],
               "common_names":[
                  "sunscald",
                  "scorch"
               ],
               "description":"Too much light can...",
               "treatment":{
                  "biological":[
                     "Move the plant...",
                     "Do not remove...",
                     "Shade..."
                  ],
                  "prevention":[
                     "Grow the...",
                     "Grow less..."
                  ]
               },
               "url":"https://www.missouribotanicalgarden.org/gardens-gardening/your-garden/help-for-the-home-gardener/advice-tips-resources/pests-and-problems/environmental/scorch.aspx",
               "local_name":"sunburn"
            }
         },
         {
            "entity_id":838,
            "name":"Feeding damage by insects",
            "probability":0.0149527593,
            "redundant":false,
            "similar_images":[
               {
                  "id":"e0995594d10243d9935ec028fa804fa4",
                  "similarity":0.3134562643403133,
                  "url":"https://plant...04fa4.jpg",
                  "url_small":"https://plant...04fa4.small.jpg"
               },
               {
                  "id":"0e2bece73b0b4728a5cda9011ed5ae02",
                  "similarity":0.3106891833077452,
                  "url":"https://plant...5ae02.jpg",
                  "url_small":"https://plant...5ae02.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "Animalia",
                  "Insecta"
               ],
               "common_names":null,
               "description":"Feeding damage by insects...",
               "treatment":{
                  "biological":[
                     "Apply ecological...",
                     "Introduce natural...",
                     "Isolate the infested..."
                  ],
                  "chemical":[
                     "If necessary, apply insecticide."
                  ],
                  "prevention":[
                     "Encourage the...",
                     "Apply dormant...",
                     "Inspect new plants for..."
                  ]
               },
               "url":"https://gardeningsolutions.ifas.ufl.edu/care/pests-and-diseases/pests/management/different-pests-different-damage.html",
               "local_name":"feeding damage by insects"
            }
         },
         {
            "entity_id":803,
            "name":"Potassium deficiency",
            "probability":0.0144948307,
            "redundant":false,
            "similar_images":[
               {
                  "id":"ca71f28411b347ba95cfa82ea260e70f",
                  "similarity":0.406572644213655,
                  "url":"https://plant...0e70f.jpg",
                  "url_small":"https://plant...0e70f.small.jpg"
               },
               {
                  "id":"09b6425026fc497bafaa93f044066db4",
                  "similarity":0.38661433276865503,
                  "url":"https://plant...66db4.jpg",
                  "url_small":"https://plant...66db4.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "abiotic",
                  "nutrient-related issue",
                  "nutrient deficiency"
               ],
               "common_names":[
                  "K deficiency"
               ],
               "description":"Potassium plays a key...",
               "treatment":{
                  "biological":[
                     "Add manure or compost to the soil.",
                     "Add wood ash.",
                     "Replant the...",
                  ],
                  "chemical":[
                     "Apply missing...",
                     "Apply missing...",
                  ],
                  "prevention":[
                     "Supply missing nutrients regularly.",
                     "Change the soil regularly.",
                     "Choose suitable...",
                  ]
               },
               "url":"https://en.wikipedia.org/wiki/Potassium_deficiency_(plants)",
               "local_name":"potassium deficiency"
            }
         },
         {
            "entity_id":457,
            "name":"Animalia",
            "probability":0.0122388704,
            "redundant":true,
            "similar_images":[
               {
                  "id":"cb1b23f4983d435796092387ed4840cc",
                  "similarity":0.39641161083949306,
                  "url":"https://plant...840cc.jpg",
                  "url_small":"https://plant...840cc.small.jpg"
               },
               {
                  "id":"2fe46c9676e9459eaff2521fdd310a3a",
                  "similarity":0.3288594006707827,
                  "url":"https://plant...10a3a.jpg",
                  "url_small":"https://plant...10a3a.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  
               ],
               "common_names":[
                  "pests"
               ],
               "description":"Disorders induced by organisms...",
               "treatment":{
                  "biological":[
                     "Remove pests...",
                     "Apply ecological...",
                     "Introduce natural...",
                     "Isolate the infested..."
                  ],
                  "chemical":[
                     "If necessary, apply..."
                  ],
                  "prevention":[
                     "Encourage the presence...",
                     "Apply dormant...",
                     "Inspect new plants for..."
                  ]
               },
               "url":"https://en.wikipedia.org/wiki/Animal",
               "local_name":"Animalia"
            }
         },
         {
            "entity_id":925,
            "name":"Impact of sap-sucking insects",
            "probability":0.0118001457,
            "redundant":false,
            "similar_images":[
               {
                  "id":"acd0e4e848bb41d19f7a2e007c889151",
                  "similarity":0.4216526530523182,
                  "url":"https://plant...89151.jpg",
                  "url_small":"https://plant...89151.small.jpg"
               },
               {
                  "id":"dbc0b63526594c4197958397fd1f7eba",
                  "similarity":0.37474691239870006,
                  "url":"https://plant...f7eba.jpg",
                  "url_small":"https://plant...f7eba.small.jpg"
               }
            ],
            "disease_details":{
               "cause":null,
               "classification":[
                  "Animalia",
                  "Insecta",
                  "feeding damage by insects",
                  "sap-sucking pests"
               ],
               "common_names":null,
               "description":"Group of pests including...",
               "treatment":{
                  "biological":[
                     "Apply...",
                     "Introduce...",
                     "Isolate the infested..."
                  ],
                  "chemical":[
                     "If necessary, apply insecticide."
                  ],
                  "prevention":[
                     "Encourage the...",
                     "Apply...",
                     "Inspect new..."
                  ]
               },
               "url":"https://plant...",
               "local_name":"impact of sap-sucking insects"
            }
         }
      ]
   }
}
```