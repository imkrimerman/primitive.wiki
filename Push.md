#Push
Adds item to the end of Container,
```php
use im\Primitive\Container;

$array = [ 0 => 'someItem',
          'other'  => 'otherItem'
          'nested' => 
                  ['some' => 'thing']
];

$container = new Container($array);

$container->push('value');
//Result
[ 0      => 'someItem',
'other'  => 'otherItem',
'nested' => ['some' => 'thing'],
  1      => 'value'
];

//Or specify key to push 
$container->push('value', 'new');
//Result
[ 0      => 'someItem',
'other'  => 'otherItem',
'nested' => ['some' => 'thing'],
'new'    => 'value'
];
//If key exists it will be overwriting
$container->push('value', 'nested');
//Result
[ 0      => 'someItem',
'other'  => 'otherItem',
'nested' => 'value'
];
```
