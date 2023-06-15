Maybe you want to respond a paginated data and like to have entity data and pagination data separated.`withPagination( )` method is for this:

```php
  return apiful($users)->withPagination();
```

```json
{
  "status": "success",
  "status_code": 200,
  "message": "OK",
  "data": [...],
  "pagination": ... // Pagination links, current_page, ...
}
```