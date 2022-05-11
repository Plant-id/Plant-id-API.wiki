Get list of all diseases classes identified by the **[Plant.id Health assesment](https://web.plant.id/plant-health-assessment/)**.

You need to [authenticate with your API key](https://github.com/Plant-id/Plant-id-API/wiki/Authentication) when sending the request. No additional parameters are required.

⚠️ *This endpoint is not a standard part of the Plant.id Health assessment and is not enabled by default. It is intended mainly for internal use. If you think you are entitled to use it, contact us at business@plant.id.*

# Request

Endpoint:
- ```https://api.plant.id/v2/diseases_info```

Request method:
- POST

# Response
The response is a simple JSON. Keys represent diseases classes, which Plant.id can identify.

Example:
```
{
   "Abiotic":{
      "entity_id":456,
      "parent":"None",
      "parents":[    
      ]
   },
   ...
   "Aphids":{
      "entity_id":704,
      "parent":"Sternorrhyncha",
      "parents":[
         "Animalia",
         "Insecta",
         "Hemiptera",
         "Sternorrhyncha"
      ]
   },
   ...
   "Downy mildew":{
      "entity_id":1014,
      "parent":"Peronosporaceae",
      "parents":[
         "Chromista",
         "Peronosporea",
         "Peronosporaceae"
      ]
   ...
}
```