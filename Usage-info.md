You can use following request to get stats about your API key limits and usage.

```https://api.plant.id/v2/usage_info```

## Request
Send POST request to the end point above. Set `Content-Type` to `"application/json"` in headers. Do not forget to [authenticate](https://github.com/Plant-id/Plant-id-API/wiki/Authentication).

## Response
The response is a simple json.

Example:
```
{
  "active": True,
  "daily_limit": None,
  "weekly_limit": 200,
  "monthly_limit": None,
  "total_limit": None,
  "is_closed": False,
  "used_day": 5,
  "used_week": 5,
  "used_month": 11,
  "used_total": 11,
  "remaining_day": None,
  "remaining_week": 195,
  "remaining_month": None,
  "remaining_total": None
}
```