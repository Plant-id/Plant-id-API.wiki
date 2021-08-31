The list of all available modifiers of Plant.id API. Modifiers are string values is the list called modifiers which is a request parameter.

# Speed & accuracy

The API speed and accuracy can be changed with one of the following modifiers:

`"crops_fast"` - default

`"crops_simple"` - faster identification with lower accuracy

`"crops_medium"` - slower identification with higher accuracy

# Similar images
Plant.id API provide representative images of a suggested taxon (species or genus). The representative images are not static; they are selected based on the similarity with photos uploaded by your customer to achieve user satisfaction.
[See explanation video.](https://youtu.be/nT-LimQn0dk)

`"similar_images"`

# Plant Health Assessment
Use one of the following modifiers to get health status of your plant. See the model specification on [the product website](https://web.plant.id/plant-health-assessment/).

`"health_all"` - get plant health assessment (costs 1 extra credit), more info about Health Assessment

`"health_auto"` - get plant health assessment only if the plant is not healthy (costs 1 extra credit when the plant is not healthy), more info about Health Assessment

`"health_probability"` - get probability (both % and bool) whether the plant looks healthy, more info about Health Assesment