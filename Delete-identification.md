If you want to delete some of your previous identification, use one of the following endpoints.

* ```https://api.plant.id/v2/delete_identification/ID``` (`ID` is the ID of the identification you want to delete.)

* ```https://api.plant.id/v2/delete_identification/custom_id/CUSTOM_ID``` (`CUSTOM_ID` is the custom ID of the identification that you set up earlier.)

## Request
Send POST request to the end point above. Set `Content-Type` to `"application/json"` in headers. Include following key in the `param` json:
- **`api_key`**- your [API key](https://web.plant.id/plant-identification-api/)