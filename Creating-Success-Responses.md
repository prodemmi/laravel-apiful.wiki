### success( )

```php
  $orders = Order::all();

  return apiful($orders)->success();
  // Or
  return apiful()->withData($orders)->success();
```

### noContent( )

```php
  apiful()->noContent();
```