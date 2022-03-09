_Send ill plant photos to our back end, and get the JSON result with information about the plant's health and identifies specific problems._

See the Plant.id Health Assessment [product page](https://web.plant.id/plant-health-assessment/).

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
- `disease_details` - list of strings, that determines which information about the plant diseases (e.g. description, treatment) will be included in the response, see [the list of available disease details](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)
- `custom_id` - unique identifier you can set for your purpose (int)
- `datetime` - timestamp in seconds (int)
- `identification_timeout` - timeout limit in seconds (int, default `20` second, max. `20` seconds) If the identification takes more than the given number of _seconds_, identification info without any suggestion is returned.

See the request examples in different programming languages in [our repository](https://github.com/flowerchecker/Plant-id-API).

# Response
JSON response example:

```JSON
{
   "id":38021713,
   "custom_id":null,
   "meta_data":{
      "latitude":null,
      "longitude":null,
      "date":"2022-03-02",
      "datetime":"2022-03-02"
   },
   "uploaded_datetime":1646236965.40923,
   "finished_datetime":1646236965.711492,
   "images":[
      {
         "file_name":"53956826355f4ba992be8793f0b523e1.jpg",
         "url":"https://plant.id/media/images/53956826355f4ba992be8793f0b523e1.jpg"
      }
   ],
   "modifiers":[
      "disease_similar_images",
      "health_only"
   ],
   "secret":"8V...lt",
   "fail_cause":null,
   "countable":true,
   "feedback":null,
   "is_plant_probability":0.9966681005,
   "is_plant":true,
   "health_assessment":{
      "is_healthy_probability":0.013120240000000005,
      "is_healthy":false,
      "diseases":[
         {
            "classification":[
               
            ],
            "entity_id":1082,
            "name":"Senescence",
            "probability":0.3770992605,
            "similar_images":[
               {
                  "id":"9d6b314478c945b5b9ee637f746a9e63",
                  "similarity":0.46513711044224343,
                  "url":"https://plant-id...746a9e63.jpg",
                  "url_small":"https://plant-id...746a9e63.small.jpg"
               },
               {
                  "id":"798030322ee947888b1f020702c66b56",
                  "similarity":0.4236354240430177,
                  "url":"https://plant-id...02c66b56.jpg",
                  "url_small":"https://plant-id...02c66b56.small.jpg"
               }
            ],
            "disease_details":{
               "description":"Senescence is a process of...",
               "treatment":{
                  "biological":[
                     "Remove..."
                  ],
                  "prevention":[
                     "Prevent plant..."
                  ]
               },
               "name":"Senescence"
            }
         },
         {
            "classification":[
               "Abiotic"
            ],
            "entity_id":941,
            "name":"Water-related issue",
            "probability":0.18149220100000002,
            "similar_images":[
               {
                  "id":"65035e55a4fe40f4b9340899fd19565d",
                  "similarity":0.4411890050468599,
                  "url":"https://plant-id...fd19565d.jpg",
                  "url_small":"https://plant-id...fd19565d.small.jpg"
               },
               {
                  "id":"f79898f7285d42c9b9aacb1839161331",
                  "similarity":0.3875158052823519,
                  "url":"https://plant-id...39161331.jpg",
                  "url_small":"https://plant-id...39161331.small.jpg"
               }
            ],
            "disease_details":{
               "description":"Water-related abiotic issues refer to...",
               "treatment":{
                  "biological":[
                     "Maintain...",
                     "Replant the plant - select appropriate soil.",
                     "Select appropriate...",
                     "Temporarily..."
                  ],
                  "prevention":[
                     "Avoid...",
                     "Grow less..."
                  ]
               },
               "name":"water-related issue"
            }
         },
         {
            "classification":[
               "Abiotic",
               "Water-related issue"
            ],
            "entity_id":899,
            "name":"Water excess and/or uneven watering",
            "probability":0.1735444149,
            "similar_images":[
               {
                  "id":"86e25872a1254013aef7ecc0a48f98c5",
                  "similarity":0.44015069598010687,
                  "url":"https://plant-id...a48f98c5.jpg",
                  "url_small":"https://plant-id...a48f98c5.small.jpg"
               },
               {
                  "id":"d43f57fdeacb447a8bd325eb51a0a808",
                  "similarity":0.33985912295285536,
                  "url":"https://plant-id...51a0a808.jpg",
                  "url_small":"https://plant-id...51a0a808.small.jpg"
               }
            ],
            "disease_details":{
               "description":"Water excess...",
               "treatment":{
                  "biological":[
                     "Maintain suitable...",
                     "Select appropriate...",
                     "Temporarily..."
                  ],
                  "prevention":[
                     "Improve soil drainage.",
                     "Avoid...",
                     "Grow less..."
                  ]
               },
               "name":"water excess or uneven watering"
            }
         },
         {
            "classification":[
               
            ],
            "entity_id":456,
            "name":"Abiotic",
            "probability":0.15672104804999998,
            "similar_images":[
               {
                  "id":"35f94ad1bab3476a8c855f3d4336b8e7",
                  "similarity":0.3916213542080027,
                  "url":"https://plant-id...4336b8e7.jpg",
                  "url_small":"https://plant-id...4336b8e7.small.jpg"
               },
               {
                  "id":"d953376efe954b3c9d71220917b833e4",
                  "similarity":0.35387375344364935,
                  "url":"https://plant-id...17b833e4.jpg",
                  "url_small":"https://plant-id...17b833e4.small.jpg"
               }
            ],
            "disease_details":{
               "description":"Abiotic disorders are...",
               "treatment":{
                  "prevention":[
                     "Choose a...",
                     "Grow plants adapted...",
                     "Grow less sensitive..."
                  ]
               },
               "name":"abiotic"
            }
         },
         {
            "classification":[
               
            ],
            "entity_id":458,
            "name":"Fungi",
            "probability":0.07065255465000002,
            "similar_images":[
               {
                  "id":"fc9b0dc5a14d4bdfa6b4001fc9914802",
                  "similarity":0.2878789148196093,
                  "url":"https://plant-id...c9914802.jpg",
                  "url_small":"https://plant-id...c9914802.small.jpg"
               },
               {
                  "id":"f2e62f6b1f184056bdf11849459f1334",
                  "similarity":0.2590953038837532,
                  "url":"https://plant-id...459f1334.jpg",
                  "url_small":"https://plant-id...459f1334.small.jpg"
               }
            ],
            "disease_details":{
               "description":"Fungi take energy...",
               "treatment":{
                  "biological":[
                     "If possible...",
                     "Apply ecological..."
                  ],
                  "chemical":[
                     "If necessary, apply a fungicide."
                  ],
                  "prevention":[
                     "Use resistant...",
                     "Avoid overwatering...",
                     "Improve the air...",
                     "Avoid prolonged wetting...",
                     "Rotate...",
                     "Disinfect..."
                  ]
               },
               "name":"Fungi"
            }
         },
         {
            "classification":[
               "Senescence",
               "Natural senescence"
            ],
            "entity_id":984,
            "name":"Finished flowering period",
            "probability":0.03427669315,
            "similar_images":[
               {
                  "id":"27c08058f38640c5b2c9d9b1803af75f",
                  "similarity":0.4636568202217024,
                  "url":"https://plant-id...803af75f.jpg",
                  "url_small":"https://plant-id...803af75f.small.jpg"
               },
               {
                  "id":"c3aa8350f46845a887161a874e456046",
                  "similarity":0.3720016100066951,
                  "url":"https://plant-id...4e456046.jpg",
                  "url_small":"https://plant-id...4e456046.small.jpg"
               }
            ],
            "disease_details":{
               "description":"The finished flowering period is part...",
               "treatment":{
                  "biological":[
                     "Remove flowers..."
                  ],
                  "prevention":[
                     "Regularly remove...",
                     "Supply the plant..."
                  ]
               },
               "name":"finished flowering period"
            }
         },
         {
            "classification":[
               "Abiotic",
               "nutrient-related issue"
            ],
            "entity_id":801,
            "name":"Nutrient deficiency",
            "probability":0.01735250161,
            "similar_images":[
               {
                  "id":"53a9c4b714664409b6b36ae438d32a3a",
                  "similarity":0.43084311058299507,
                  "url":"https://plant-id...38d32a3a.jpg",
                  "url_small":"https://plant-id...38d32a3a.small.jpg"
               },
               {
                  "id":"095a1a38d7574e9ba8705cb2f9f29441",
                  "similarity":0.2533289791720741,
                  "url":"https://plant-id...f9f29441.jpg",
                  "url_small":"https://plant-id...f9f29441.small.jpg"
               }
            ],
            "disease_details":{
               "description":"Nutrient deficiency is caused by...",
               "treatment":{
                  "biological":[
                     "Add manure or...",
                     "Replant the plant..."
                  ],
                  "chemical":[
                     "Apply missing...",
                     "Apply..."
                  ],
                  "prevention":[
                     "Supply missing...",
                     "Change the...",
                     "Choose suitable..."
                  ]
               },
               "name":"nutrient deficiency"
            }
         },
         {
            "classification":[
               "Senescence"
            ],
            "entity_id":922,
            "name":"Dead plant",
            "probability":0.01088195385,
            "similar_images":[
               {
                  "id":"e17893958c1146748e1d182b35adf32d",
                  "similarity":0.36172073895028245,
                  "url":"https://plant-id...35adf32d.jpg",
                  "url_small":"https://plant-id...35adf32d.small.jpg"
               },
               {
                  "id":"693828ac92074da895ac11c4bd7fb58e",
                  "similarity":0.24685342039209168,
                  "url":"https://plant-id...bd7fb58e.jpg",
                  "url_small":"https://plant-id...bd7fb58e.small.jpg"
               }
            ],
            "disease_details":{
               "description":"Plant death due...",
               "treatment":{
                  "prevention":[
                     "Monitor the plant."
                  ]
               },
               "name":"dead plant"
            }
         }
      ],
      "diseases_simple":[
         {
            "name":"Senescence",
            "probability":0.3770992605
         },
         {
            "name":"Abiotic",
            "probability":0.15672104804999998
         },
         {
            "name":"Fungi",
            "probability":0.07065255465000002
         }
      ]
   }
}
```