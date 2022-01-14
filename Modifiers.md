The list of all available modifiers of Plant.id API. Modifiers are string values is the list called `modifiers` which is a request parameter.

Example:

`"modifiers": ["crops_fast", "similar_images", "health_all", "disease_similar_images"]`

# Speed & accuracy

The API speed and accuracy can be changed with one of the following modifiers:

* `"crops_fast"` - default

* `"crops_simple"` - faster identification with lower accuracy

* `"crops_medium"` - slower identification with higher accuracy

# Similar images
Plant.id API provides representative images of a suggested taxon (species or genus) and suggested health issues. The representative images are not static; they are selected based on the similarity with photos uploaded by your customer to achieve user satisfaction.
[See explanation video.](https://youtu.be/nT-LimQn0dk)

* `"similar_images"` - similar images of the suggested taxon (species or genus)
* `"disease_similar_images"` - similar images of the suggested health issue (works only when `"health_all"` or `"health_auto"` modifier is used and the plant is not healthy)

# Plant Health Assessment
Use one of the following modifiers to get the health status of your plant. Learn about the model specification on [the product website](https://web.plant.id/plant-health-assessment/) or see the technical documentation on [Plant.id Health Assessment feature](https://github.com/flowerchecker/Plant-id-API/wiki/Plant.id-Health-Assessment).

* `"health_all"` - get plant health assessment (costs 1 extra credit)

* `"health_auto"` - get plant health assessment only if the plant is not healthy (costs 1 extra credit when the plant is not healthy)

* `"health_probability"` - get probability (both % and bool) whether the plant looks healthy