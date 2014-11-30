#Access

```php
$array = [ 0 => 'someItem',
          'other'  => 'otherItem'
          'nested' => 
                  ['some' => 'thing']
];
```

Accessing
---------
```php
$container = new Container($array);

$item = $container[0];
$item = $container->item;
```
Setting
-------
```php
$container = new Container($array);

$container['new'] = 'foo';
$container->new   = 'bar';
$container->eq('foo', 'other value');


```
