### error (mixed $errors)

```php
  apiful()->error($validationErrors);
```

### exception (Throwable $exception)

You could pass the exception to the apiful and will return a response based on ExceptionDecorator

```php
public function index(Request $request)
{

    try {
    
      return apiful()->success();
    
    }catch (\Exception $e){
    
      return apiful()->exception($e);
      //    Or
      return apiful($e);
    
    }

}
```
Response is :

```json
{
  "status": "error",
  "status_code": 500,
  "meta": [],
  "message": "This is exception message",
  "errors": {
    "trace": [...],
    "file": "ApiController.php",
    "line": 21
  }
}
```

You could set `trace => false` to disable exception tracing in `apiful.php` config file for security reasons.
Also, there are options for `line` and `file` reporting.

```php
'errors'     => [
    'trace' => false,
    'file'  => true,
    'line'  => true
]
```

### badRequest ()

```php
  apiful()->badRequest();
```

### unauthorized ()

```php
  apiful()->unauthorized();
```

### forbidden ()

```php
  apiful()->forbidden();
```

### internal ()

```php
  apiful()->internal();
```

### notAcceptable ()

```php
  apiful()->notAcceptable();
```