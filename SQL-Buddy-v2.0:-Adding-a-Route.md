### Step 1

Open up `bootstrap/routes.php` and add a new route:

```php
$router->add('/example', 'ExampleController::index');
```

If you need to do anything more complex you can access the underlying [RouteCollection](http://api.symfony.com/3.0/Symfony/Component/Routing/RouteCollection.html) instance by doing:

```php
$router->routes()->add(...);
```

More more info see the [Symfony routing docs](http://symfony.com/doc/current/components/routing/introduction.html).

### Step 2

Create a new controller in `src/Controllers` with the same name you added in your route. It should look something like:

```php
<?php

namespace SQLBuddy\Controllers;

use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;

class ExampleController extends BaseController
{
    public function index()
    {
        return $this->view('example');
    }
}
```

If you need it you can type hint [`Request $request`](http://api.symfony.com/2.7/Symfony/Component/HttpFoundation/Request.html) in the method parameters. Controller methods should return a [Symfony Response](http://api.symfony.com/2.7/Symfony/Component/HttpFoundation/Response.html). 

For convenience a `view($template, $data = [])` method exists to return a [Blade template](https://laravel.com/docs/5.2/blade) (in the `resources/views` folder).