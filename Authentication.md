You will need your API key - get one [here](https://web.plant.id/plant-identification-api/). There are 3 possible ways of authentication:

## Using the request header
Set the `Api-Key` key in the headers json.

Python example:
```Python
headers = {
    "Content-Type": "application/json",
    "Api-Key": "123abc",
    }

response = requests.post("https://api.plant.id/v2/usage_info",
                         headers=headers)
```

## Basic authentication
See details here: [https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization).
Use following credentials:
- **username:** "client"
- **password:** _YOUR_API_KEY_

Python example:
```Python
headers = {
    "Content-Type": "application/json",
     }

response = requests.post("https://api.plant.id/v2/usage_info",
                         headers=headers, auth=("client", "123abc"))
```

## Passing a parameter in POSTed data
Add an `"api_key"` parameter to your request.

Python example:
```Python
params = {
    "api_key": "123abc",
    }

headers = {
    "Content-Type": "application/json",
    }

response = requests.post("https://api.plant.id/v2/usage_info",
                         json=params,
                         headers=headers)
```