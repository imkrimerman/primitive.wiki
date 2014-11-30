#Length
Container always knows `length`
------
```php
use im\Primitive\Container;

$array = [ 0 => 'someItem',
          'other'  => 'otherItem'
          'nested' => 
                  ['some' => 'thing']
];

$container = new Container($array);

$length = $container->length;

//Result 3
```
***

You can also check
```php
$bool = $container->isEmpty();
//Result false
//or
$bool = $container->isNotEmpty();
//Result true
```