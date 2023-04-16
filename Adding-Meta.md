Sometimes you want to send additional information along with the data. For example, in dynamic forms. Meta comes into play here:

### withMeta( array|Closure $meta )
```php
  return apiful($user)->withMeta(['labels' => $labels, 'default_values' => $defaultValues]);
```

```json
{
  "status": "success",
  "status_code": 200,
  "message": "OK",
  "data": [...],
  "meta": {
    "labels": {
      "username": "Username",
      "first_name": "First Name",
      "last_name": "Last Name",
      ...
    },
    "default_values": {
      "first_name": "Dear"
    }
  }
}
```