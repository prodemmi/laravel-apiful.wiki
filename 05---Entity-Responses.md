Laravel apiful provides to send entity responses like created/deleted/updated models easily.

### created( )

```php
  apiful()->created();
```
Response is :

```json
  {
  "status": "success",
  "status_code": 201,
  "message": "Entity successfully created.",
  "data": {},
  "meta": []
}
```

### notCreated( )

```php
  apiful()->notCreated();
```

### updated( )

```php
  apiful()->updated();
```

### notUpdated( )

```php
  apiful()->notUpdated();
```

### deleted( )

```php
  apiful()->deleted();
```

### notDeleted( )

```php
  apiful()->notDeleted();
```

### notFound( )

```php
  apiful()->notFound();
```

### invalidQuery( )

```php
  apiful()->invalidQuery();
```