ℹ️ *This is a **beta version!***

Plant health assessment is a feature of Plant.id API. Apart from the plant species identification, the API can provide information about the plant's health and identify specific problems.

⚠️ *Plant.id Health Assessment is not a standard feature of Plant.id API. If you want to use it, please ask business@plant.id to enable this feature for you.*

# Request
To get plant health information, be sure to include the modifier `"health_all"` in your identification request.

```python
requests.post(
    "https://api.plant.id/v2/identify",
    json={
        "images": images,
        "modifiers": ["similar_images", "health_all"],
        "plant_details": ["common_names", "url", "wiki_description", "taxonomy"]},
    headers={
        "Content-Type": "application/json",
        "Api-Key": "Ask for one: https://web.plant.id/api-access-request/"}
    ).json()
```

# Response
You receive the following information in the JSON response:
- `is_healthy` - boolean value:
    - `true` - the plant in the photo is healthy (other fields in the response are irrelevant)
    - `false` - the plant in the photo has some problem; for further specification, see the "disorders" field
- `disorders` - list of possible problems with the plant, each contains a problem `name` and its `probability` (1--0)

You can find this JSON structure in the response of Plant.id API.
```json
"health_assessment": {
    "health_index": 0.05504798889160156,
    "is_healthy": true,
    "disorders": [
        {
            "name": "water",
            "probability": 0.4480290710926056
        },
        {
            "name": "abiotic",
            "probability": 0.21537767350673676
        },
        {
            "name": "fungi",
            "probability": 0.1354503035545349
        },
        {
            "name": "animalia",
            "probability": 0.10875249654054642
        }
    ]
}
```