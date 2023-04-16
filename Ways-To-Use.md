### Use with `apiful()` helper
```php
public function index(Request $request)
{

    return apiful($data);

}
```

### Use with `Apiful` facade
```php
public function index(Request $request)
{

    return Apiful::withData($data)->success();

}
```

### Use with `$request->apiful()`
```php
public function index(Request $request)
{

    return $request->apiful($data)->success();

}
```

You could use apiful in conditional statements:

```php
public function index(Request $request)
{

    $apiful = apiful();

    $orders = Order::all();
    
    if(...){
        //  ...
        $apiful->withData([...]);
    }elseif(...){
        //  ...
        $apiful->withData([...]);
    }else{

        $apiful->clearData();
        
    }

    return $apiful;

}
```