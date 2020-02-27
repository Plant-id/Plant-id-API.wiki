You will need your API key - get one [here](https://web.plant.id/plant-identification-api/). There are 3 possible ways of authentication:

## Passing a parameter in POSTed data
Add an `"api_key"` parameter to your request.
eg.
```
"api_key": "abc123"
```

## Basic authentication
See details here: [https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization).
Use following credentials: **username:** "client", **password** = _YOUR_API_KEY_

## Using the request header
"Api-Key"