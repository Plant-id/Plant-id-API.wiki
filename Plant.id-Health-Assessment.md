ℹ️ *This is an **beta version!***

Plant health assessment is a feature of Plant.id API. Apart from the plant species identification, the API can provide information about the plant's health and identify specific problems.

# Request
To get plant health information, be sure to include one of the following modifiers in your identification request:
* `"health_probability"` - get only `is_healthy_probability` and `is_healthy` in response (see bellow)
* `"health_all"` - get plant health information (costs additional identification credit)
* `"health_auto"` - get plant health information only in case the plant is **not** healthy (costs additional identification credit, only when the plant is not healthy)

```python
requests.post(
    "https://api.plant.id/v2/identify",
    json={
        "images": images,
        "modifiers": ["health_all"],
        # "modifiers": ["health_auto"],
        # "modifiers": ["heath_probability"],
        "plant_details": ["common_names", "url", "wiki_description", "taxonomy"]},
    headers={
        "Content-Type": "application/json",
        "Api-Key": "Ask for one: https://web.plant.id/api-access-request/"}
    ).json()
```

# Response
You receive the following information in the JSON response:
- `is_healthy_probability` - probability whether the plant is healthy or not (the threshold may change, consider using `is_healthy` field instead)
- `is_healthy` - boolean value:
    - `true` - the plant in the photo is healthy (other fields in the response are irrelevant)
    - `false` - the plant in the photo has some problem; for further specification, see the `diseases` field
- `diseases` - list of dictionaries with possible problems with the plant, each dictionary contains following keys:
    - `classification` - list with parental classes in the hierarchy of the problem, sorted from the most general to the most specific (for example: `["Animalia", "Arachnida"]`)
    - `name` - name of the problem (for example `Tetranychidae`)
    - `probability` - probability that the plant in the photo suffers from the given disorder (1--0)
- `diseases_simple` - disease evaluation of the main categories (does not include specific problems, only the general category) - list of dictionaries with following keys
    - `name` - name of the problem
    - `probability` - probability that the plant in the photo suffers from the given disorder (1--0)

You can find this JSON structure in the response of Plant.id API.
```json
"health_assessment": {
      "is_healthy_probability": 0.08732191813746399,
      "is_healthy": false,
      "diseases": [
         {
            "classification": [],
            "name": "Animalia",
            "probability": 0.9338500755999999
         },
         {
            "classification": ["Animalia"],
            "name": "Insecta",
            "probability": 0.8415332551999999
         },
         {
            "classification": ["Animalia", "Insecta"],
            "name": "Hemiptera",
            "probability": 0.595081696
         },
         {
            "classification": ["Animalia", "Insecta", "Hemiptera", "Sternorrhyncha"],
            "name": "Coccoidea",
            "probability": 0.5835658941999999
         },
         {
            "classification": [ "Animalia", "Insecta"],
            "name": "Thysanoptera",
            "probability": 0.042967240306
         },
         {
            "classification": ["Animalia", "Insecta"],
            "name": "Impact of sap-sucking insect",
            "probability": 0.036413785322
         },
      ],
      "diseases_simple": [
         {
            "name": "Animalia",
            "probability": 0.9338500755999999
         }
      ]
}
```

# Diseases
If the plant is not healthy (`is_healthy` is `false`), the problems are listed in the `diseases` list. Here we present a brief description of the main categories that may appear in the response, together with recommendations on how to treat them.

## Abiotic ☀️
#### Description
Abiotic disorder are not induced by a living organism but suboptimal environmental conditions like temperature, nutrients or watering. 

In this category the API can identify 39 different fungal diseases.

#### Examples
- Magnesium deficiency
- Root rot
- Water deficiency

#### Recommendations
- Apply suitable fertilizer.
- Different species might need different light levels. Move your plant if necessary. 
- Check the watering requirements of your plant and set watering reminders.

## Animalia 🐛
### Description
Disorders induced by organisms from the Animalia kingdom (usually pests). Pests cause direct damage by feeding on leaves, stems, roots, and other parts of the plant or by inhabiting plant tissues. Pests can also spread bacterial and viral diseases.

In this category the API can identify 14 different pest species.

### Examples
- *Aphididae*

### Recommendations
- Isolate the infested plant.
- Remove infected parts of the plant.
- Use a cloth to rub the pests off.
- Apply horticultural or insecticidal soap.
- If necessary, use pesticides.

## Bacteria 🦠
### Description
Infectious disorders induced by bacteria. Bacterial infections cause damage to plant tissues. Examples of the symptoms are vascular wilt, necrosis, soft rot, or tumors. Bacterial pathogens enter the plant through wounds. The spread of infection is facilitated by stress conditions, for example, by overwatering.

In this category the API can identify 6 different bacterial diseases.

### Examples
- *Bacterial leaf spot*

### Recommendations
- Put the infected plant in quarantine to prevent the disease from spreading.
- Prune infected parts of the plant.
- Apply bactericide in the early stage of infection.
- Prevent surface wounds that would permit the entrance of bacteria into the inner tissues.
- Dispose of the plant if necessary. 

## Canker 🟤
Cankers are areas of dead tissue infected by bacterial or fungal disease, caused by a variety of pathogens. Cankers vary in size and shape and usually appear on bark as localized, sunken lesions.

## Chromista 🦠
Kingdom Chromista includes many different plant pathogens such as Phytophthora and Pythium.

### Example
- *Phytophthora*

## Fungi 🍄
### Description
Infectious disorders induced by fungi. Fungal infections are responsible for approximately two-thirds of infectious plant diseases.

In this category the API can identify 39 different fungal diseases.

### Examples
- *Powdery mildew*

### Recommendations
- Remove affected parts of the plant.
- Use chemical and biological fungicides.

## Senescence 💀
Senescence is a process of aging of the plant that can occur due to physiological aging or environmental stress.

## Viruses 🦠
Viral diseases are infectious disorders caused by small intracellular parasites, which need host cells to survive. Some viruses are serious plant pathogens such as pepper mild mottle virus or tobacco mosaic virus.

In this category the API can identify 7 different viruses.

### Example
- *Mosaic virus*