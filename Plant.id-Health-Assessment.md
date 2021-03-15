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
    "is_healthy_probabilty": 0.05504798889160156,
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

# Disorders
If the plant is not healthy (`is_healthy` is `false`), the problems are listed in the `disorders` list. Here we present a brief description of the categories that may appear in the response, together with recommendations on how to treat them.

## Animalia 🐛
### Description
Disorders induced by organisms from the Animalia kingdom (usually pests). Pests cause direct damage by feeding on leaves, stems, roots, and other parts of the plant or by inhabiting plant tissues. Pests can also spread bacterial and viral diseases.  

### Examples
- *Aphididae* - soft-bodied Hemipterans that cause direct damage to plants and act as vectors of plant viruses

### Recommendations
- Isolate the infested plant.
- Remove infected parts of the plant.
- Use a cloth to rub the pests off.
- Apply horticultural or insecticidal soap.
- If necessary, use pesticides.

## Bacteria 🦠
### Description
Infectious disorders induced by bacteria. Bacterial infections cause damage to plant tissues. Examples of the symptoms are vascular wilt, necrosis, soft rot, or tumors. Bacterial pathogens enter the plant through wounds. The spread of infection is facilitated by stress conditions, for example, by overwatering. 

### Examples
- *Xanthomonas axonopodis citri* - a rod-shaped bacterium causing citrus canker

### Recommendations
- Put the infected plant in quarantine to prevent the disease from spreading.
- Prune infected parts of the plant.
- Apply bactericide in the early stage of infection.
- Prevent surface wounds that would permit the entrance of bacteria into the inner tissues.
- Dispose of the plant if necessary. 

## Fungi 🍄
### Description
Infectious disorders induced by fungi. Fungal infections are responsible for approximately two-thirds of infectious plant diseases.

### Examples
- *Sawadaea tulasnei* - a form of powdery mildew is a species of fungus in the family Erysiphaceae

### Recommendations
- Remove affected parts of the plant.
- Use chemical and biological fungicides.

## Abiotic ❄️
### Description
Unspecified abiotic disorder other than nutrient, light, or water-related abiotic disorder (those three are in separated categories). Abiotic disorders are not induced by a living organism but suboptimal environmental conditions.

### Examples
- frost or heat damage
- unsuitable soil pH
- chemicals toxicity

## Nutrients 🥗
### Description
Nutrient-related abiotic disorders are caused by deficiency or toxicity of macronutrients and micronutrients essential for the plant. This can be caused by a suboptimal amount of nutrients in the soil or unsuitable conditions for nutrients uptake. 

### Examples
- magnesium deficiency

### Recommendations
- Check the soil's pH, moisture level, and temperature. 
- Apply suitable fertilizer.

## Light ☀️
### Description
The light conditions-related abiotic disorder that can be caused by inadequate light intensity or quality. Different plant species differ in light requirements in terms of intensity and type (e.g., direct or indirect light).  

### Examples
- sunburn
- inadequate lighting

### Recommendations
- Different species might need different light levels. Move your plant if necessary. 
- If the plant is burnt, remove it from the direct sun. 
- Add an artificial light suitable for plants to compensate for the lack of sunlight. 

## Water 💧
### Description
Water-related abiotic disorder. It can be water excess, leading to rotting of the roots or water shortage, causing disrupted nutrient uptake. Inadequate watering also leads to higher susceptibility to infection.

### Examples
- excessive watering
- uneven watering

### Recommendations
- Remove excess water and avoid standing water. Use a container with suitable drainage.
- Remove the plant from its pot and place it on an absorbent material (e.g., newspaper or towel).
- You can also remove old soil, check the roots, and prune if rotten.
- Check the watering requirements of your plant and set watering reminders.