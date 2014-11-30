#Pop
Returns last item and removes it

----
```php
use im\Primitive\Container;

$array = [ 0 => 'someItem',
          'other'  => 'otherItem'
          'nested' => ['some' => 'thing']
];

$container = new Container($array);

$pop = $container->pop();

//Result
//$pop = ['nested' => ['some' => 'thing']]

```