When you get an output from an identification, you can confirm or unconfirm if our suggestions correspond to your plant. 

## Confirm
```https://api.plant.id/v2/confirm_suggestion/SUGGESTION_ID```

Confirm suggestion with `SUGGESTION_ID` and unconfirm all others. Use when your plant matches our suggestion.

### Request
Send POST request to the end point above. Set `Content-Type` to `"application/json"` in headers. Include following key in the `param` json:
- **`api_key`**- your [API key](https://web.plant.id/plant-identification-api/)

## Unconfirm
```https://api.plant.id/v2/unconfirm_suggestion/SUGGESTION_ID```

Unconfirm previously confirmed suggestion with `SUGGESTION_ID`.

### Request
Send POST request to the end point above. Set `Content-Type` to `"application/json"` in headers. Include following key in the `param` json:
- **`api_key`**- your [API key](https://web.plant.id/plant-identification-api/)