Creating your responses with apiful is so easy with decorators. First of all, run the artisan command to create a decorator

```shell
php artisan make:decorator MySuccessDecorator
```

The decorator will be created in `app/Http/Decorators/MySuccessDecorator.php`.You could return everything like:

```php

<?php

namespace App\Http\Decorators;


use Prodemmi\Apiful\ApifulDecorator;

class MySuccessDecorator implements ApifulDecorator
{

    public function toArray(array $response) : array
    {

        return [
          'success' => true,
          'message' => data_get($response, 'message', ''),
          'data'    => data_get($response, 'data', [])
        ];

    }

}
```

And after that, you should change the success decoration in the config file:

```php
'decorators' => [
    'success'            => \Prodemmi\Apiful\Decorators\MySuccessDecorator::class, // Changed
    'error'              => \Prodemmi\Apiful\Decorators\ErrorDecorator::class,
    'exception'          => \Prodemmi\Apiful\Decorators\ExceptionDecorator::class,
    'pagination'         => \Prodemmi\Apiful\Decorators\PaginationDecorator::class
]
```

You could change decorations for error, exception, pagination, or add new decorations:

```php
'decorators' => [
    'success'            => \Prodemmi\Apiful\Decorators\SuccessDecorator::class,
    'error'              => \Prodemmi\Apiful\Decorators\ErrorDecorator::class,
    'exception'          => \Prodemmi\Apiful\Decorators\ExceptionDecorator::class,
    'pagination'         => \Prodemmi\Apiful\Decorators\PaginationDecorator::class,
    'new_decorator'      => \Prodemmi\Apiful\Decorators\NewDecorator::class //  New decoration
]
```

And use it like this:

```php
  return apiful()->withDecorator('new_decorator')->withData($data);
  // Or
  return apiful()->withDecorator(NewDecorator::class)->withData($data);
```