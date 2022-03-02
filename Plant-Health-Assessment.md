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
- `disease_details` - list of strings, that determines which information about the plant diseases (e.g. description) will be included in the response, see [the list of available disease details](https://github.com/flowerchecker/Plant-id-API/wiki/Disease-details)
- `custom_id` - identifier you can set for your purpose (int)
- `datetime` - timestamp in seconds (int)
- `identification_timeout` - timeout limit in seconds (int, default `20` second, max. `20` seconds) If the identification takes more than the given number of _seconds_, identification info without any suggestion is returned.

See the request examples in different programming languages in [our repository](https://github.com/flowerchecker/Plant-id-API).

# Response
JSON response example:

```JSON
{
   "id":38020884,
   "custom_id":null,
   "meta_data":{
      "latitude":null,
      "longitude":null,
      "date":"2022-03-02",
      "datetime":"2022-03-02"
   },
   "uploaded_datetime":1646236029.160744,
   "finished_datetime":1646236029.46514,
   "images":[
      {
         "file_name":"80c9a092c08a4ec88030008e56cda888.jpg",
         "url":"https://plant.id/media/images/80c9a092c08a4ec88030008e56cda888.jpg"
      }
   ],
   "modifiers":[
      "disease_similar_images",
      "health_only"
   ],
   "secret":"yU...eU",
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
            "probability":0.37709923050000005,
            "similar_images":[
               {
                  "id":"9d6b314478c945b5b9ee637f746a9e63",
                  "similarity":0.46513702582379035,
                  "url":"https://plant-id...46a9e63.jpg",
                  "url_small":"https://plant-id...7f746a9e63.small.jpg"
               },
               {
                  "id":"798030322ee947888b1f020702c66b56",
                  "similarity":0.4236354547125025,
                  "url":"https://plant-id...2c66b56.jpg",
                  "url_small":"https://plant-id...0702c66b56.small.jpg"
               }
            ]
         },
         {
            "classification":[
               "Abiotic"
            ],
            "entity_id":941,
            "name":"Water-related issue",
            "probability":0.1814919895,
            "similar_images":[
               {
                  "id":"65035e55a4fe40f4b9340899fd19565d",
                  "similarity":0.441188983705865,
                  "url":"https://plant-id...d19565d.jpg",
                  "url_small":"https://plant-id...99fd19565d.small.jpg"
               },
               {
                  "id":"f79898f7285d42c9b9aacb1839161331",
                  "similarity":0.38751571293669795,
                  "url":"https://plant-id...9161331.jpg",
                  "url_small":"https://plant-id...1839161331.small.jpg"
               }
            ]
         },
         {
            "classification":[
               "Abiotic",
               "Water-related issue"
            ],
            "entity_id":899,
            "name":"Water excess and/or uneven watering",
            "probability":0.17354424685,
            "similar_images":[
               {
                  "id":"86e25872a1254013aef7ecc0a48f98c5",
                  "similarity":0.44015066749096304,
                  "url":"https://plant-id...48f98c5.jpg",
                  "url_small":"https://plant-id...c0a48f98c5.small.jpg"
               },
               {
                  "id":"d43f57fdeacb447a8bd325eb51a0a808",
                  "similarity":0.33985905396772464,
                  "url":"https://plant-id...1a0a808.jpg",
                  "url_small":"https://plant-id...eb51a0a808.small.jpg"
               }
            ]
         },
         {
            "classification":[
               
            ],
            "entity_id":456,
            "name":"Abiotic",
            "probability":0.15672076855,
            "similar_images":[
               {
                  "id":"35f94ad1bab3476a8c855f3d4336b8e7",
                  "similarity":0.3916212810503783,
                  "url":"https://plant-id...336b8e7.jpg",
                  "url_small":"https://plant-id...3d4336b8e7.small.jpg"
               },
               {
                  "id":"d953376efe954b3c9d71220917b833e4",
                  "similarity":0.35387360712942884,
                  "url":"https://plant-id...7b833e4.jpg",
                  "url_small":"https://plant-id...0917b833e4.small.jpg"
               }
            ]
         },
         {
            "classification":[
               
            ],
            "entity_id":458,
            "name":"Fungi",
            "probability":0.07065254815000001,
            "similar_images":[
               {
                  "id":"fc9b0dc5a14d4bdfa6b4001fc9914802",
                  "similarity":0.2878788413487436,
                  "url":"https://plant-id...9914802.jpg",
                  "url_small":"https://plant-id...1fc9914802.small.jpg"
               },
               {
                  "id":"f2e62f6b1f184056bdf11849459f1334",
                  "similarity":0.2590952899020607,
                  "url":"https://plant-id...59f1334.jpg",
                  "url_small":"https://plant-id...49459f1334.small.jpg"
               }
            ]
         },
         {
            "classification":[
               "Senescence",
               "Natural senescence"
            ],
            "entity_id":984,
            "name":"Finished flowering period",
            "probability":0.0342767183,
            "similar_images":[
               {
                  "id":"27c08058f38640c5b2c9d9b1803af75f",
                  "similarity":0.46365679166311347,
                  "url":"https://plant-id...03af75f.jpg",
                  "url_small":"https://plant-id...b1803af75f.small.jpg"
               },
               {
                  "id":"c3aa8350f46845a887161a874e456046",
                  "similarity":0.3720016074591621,
                  "url":"https://plant-id...e456046.jpg",
                  "url_small":"https://plant-id...874e456046.small.jpg"
               }
            ]
         },
         {
            "classification":[
               "Abiotic",
               "nutrient-related issue"
            ],
            "entity_id":801,
            "name":"Nutrient deficiency",
            "probability":0.01735249602,
            "similar_images":[
               {
                  "id":"53a9c4b714664409b6b36ae438d32a3a",
                  "similarity":0.4308430998600581,
                  "url":"https://plant-id...8d32a3a.jpg",
                  "url_small":"https://plant-id...e438d32a3a.small.jpg"
               },
               {
                  "id":"095a1a38d7574e9ba8705cb2f9f29441",
                  "similarity":0.2533289226692187,
                  "url":"https://plant-id...9f29441.jpg",
                  "url_small":"https://plant-id...b2f9f29441.small.jpg"
               }
            ]
         },
         {
            "classification":[
               "Senescence"
            ],
            "entity_id":922,
            "name":"Dead plant",
            "probability":0.0108819483,
            "similar_images":[
               {
                  "id":"e17893958c1146748e1d182b35adf32d",
                  "similarity":0.3617207201321966,
                  "url":"https://plant-id...5adf32d.jpg",
                  "url_small":"https://plant-id...2b35adf32d.small.jpg"
               },
               {
                  "id":"693828ac92074da895ac11c4bd7fb58e",
                  "similarity":0.24685336272096417,
                  "url":"https://plant-id...d7fb58e.jpg",
                  "url_small":"https://plant-id...c4bd7fb58e.small.jpg"
               }
            ]
         }
      ],
      "diseases_simple":[
         {
            "name":"Senescence",
            "probability":0.37709923050000005
         },
         {
            "name":"Abiotic",
            "probability":0.15672076855
         },
         {
            "name":"Fungi",
            "probability":0.07065254815000001
         }
      ]
   }
}
```