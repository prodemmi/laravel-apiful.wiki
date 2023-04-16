Sometimes you need to send your API responses in a special format.

```php
public function index(Request $request)
{

    $orders = Order::all();

    return apiful()
        ->withMessage("Orders List")
        ->withData($orders)
        ->withStatusCode(200)
        ->withDecorator(...)
        ->withHeader([...]);

}
```

And the response is this:

```json
{
  "status": "success",
  "status_code": 200,
  "message": "Orders List",
  "data": [...],
  "meta": []
}
```

# Installation

```composer require prodemmi/laravel-apiful```

# Publish

By default apiful uses entity messages in lang files. To change these messages you could publish and change apiful lang by this command:

```shell
php artisan vendor:publish --tag="apiful-lang"
```
# Usage

Types of responses are:

- Success
- Error And Exception
- Entity
- Custom response using [Decorators](#decorators)