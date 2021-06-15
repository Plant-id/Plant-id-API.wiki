```https://api.plant.id/v2/diseases_info```

Get info about all diseases identified by the **[Plant.id Health assesment](https://web.plant.id/plant-health-assessment/)** feature.

You need to [authenticate with your API key](https://github.com/Plant-id/Plant-id-API/wiki/Authentication) when sending the request. No additional parameters are required.

⚠️ *This endpoint is not a standard part of the Plant.id Health assessment feature and is not enabled by default. It is intended mainly for internal use. If you think you are entitled to use it, contact us at business@plant.id.*

## Response
The response is a simple JSON. Keys represent diseases classes, which Plant.id can identify.

Example:
```
{
  "Tetranychidae": {
      "aliases": [
         "spider mite",
         "twospotted spider mite"
      ],
      "description": "Tetranychidae (spider mites) are...",
      "symptom": false,
      "parent": "Animalia",
      "parents": [
         "Animalia"
      ],
      "url": "https://en.wikipedia.org/wiki/Spider_mite",
      "classification": [
         "Animalia",
         "Arachnida"
      ]
   },
   ...
}
```