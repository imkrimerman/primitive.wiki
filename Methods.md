#Construct
Container can be constructed from array, json or file (json or serialized array)

`project/path/to/source.json`
```json
{
  "item": "someItem",
  "other": "otherItem",
  "nested": {
    "some": "thing"
  }
}
```
`project/path/to/app.php`
```php
use im\Primitive\Container;

$json  = '{
  "item": "someItem",
  "other": "otherItem",
  "nested": {
    "some": "thing"
  }
}';

$array = [ 0 => 'someItem',
          'other'  => 'otherItem'
          'nested' => 
                  ['some' => 'thing']
];

$containerEmpty     = new Container;
$containerFromArray = new Container($array);
$containerFromJson  = new Container($json);
$containerFromFile  = new Container('project/path/to/source.json');
```
or use short syntax
```php
$containerEmpty     = a();
$containerFromArray = a($array);
$containerFromJson  = a($json);
$containerFromFile  = a('project/path/to/source.json');
``` 

Usage
=====
#Construct
Container can be constructed from array, json or file (json or serialized array)

`project/path/to/source.json`
```json
{
  "item": "someItem",
  "other": "otherItem",
  "nested": {
    "some": "thing"
  }
}
```
`project/path/to/app.php`
```php
use im\Primitive\Container;

$json  = '{
  "item": "someItem",
  "other": "otherItem",
  "nested": {
    "some": "thing"
  }
}';

$array = [ 0 => 'someItem',
          'other'  => 'otherItem'
          'nested' => 
                  ['some' => 'thing']
];

$containerEmpty     = new Container;
$containerFromArray = new Container($array);
$containerFromJson  = new Container($json);
$containerFromFile  = new Container('project/path/to/source.json');
```
or use short syntax
```php
$containerEmpty     = a();
$containerFromArray = a($array);
$containerFromJson  = a($json);
$containerFromFile  = a('project/path/to/source.json');
``` 
Length
------
Container always knows its length
```php
$length = $container->length;
```
You can check
```php
$container->isEmpty();
//or
$container->isNotEmpty();
```
Push
-----
```php
$container->push('value');
//or specify key to push 
//if key is array or Container it will be pushed inside
$container->push('value', 'nested');
```
Pop
----
```php
$pop = $container->pop();
```
Unshift
-----
```php
$container->unshift('value');
```
Shift
-----
```php
$shift = $container->shift();
```
Find value
----
```php
//Returns index
$index = $container->find('someValue');
```
Has
----
```php
//Check if Container has value
$bool = $container->has('someItem');
```
Has key
----
```php
//Check if Container has key
$bool = $container->hasKey('item');
```
First key
-----
```php
//Get first key
$firstKey = $container->firstKey();
```
Last key
----
```php
//Get last key
$lastKey = $container->lastKey();
```
First value
----
```php
//Get first value and assign to Container (useful for chaining)
$container->first()
//or return first value
$first = $container->first(true);
```
Last value
----
```php
//Get last value and assign to Container (useful for chaining)
$container->last()
//or return last value
$last = $container->last(true);
```
Unique
----
```php
//Remove duplicated values
$container->unique();
```
Keys
----
```php
//Get keys
$keys = $container->keys();
```
Values
----
```php
Get values
$values = $container->values();
```
Keys and values divided
-----
```php
$divided = $container->divide();
//Returns new Container with keys and values 
//divided in two arrays with indexes 'keys' and 'values'
```
Shuffle
-----
```php
$container->shuffle();
```
Implode
----
```php
//Container will flatten all items and implode them
$string = $container->implode();
//You can specify delimiter (whitespace by default)
$string = $container->implode(',');
```
Chunk
----
```php
//Returns split Container into chunks each wrapped with new Container
$size = 3;
$chunked = $container->chunk($size);
```
Combine
----
```php
//You can specify what to combine 'keys' or 'values' with the second argument
//Length of the first parameter should math Container length

//If you have Container with 2 items
$container->combine(['key_1', 'key_2'], 'keys');
//or
$container->combine(['value_1', 'value_2'], 'values');
```
Filter
-----
```php
//Returns new Container with filtered items
[1, 2, 3, 'foo'];

$filtered = $container->filter('is_int');

//Result [1, 2, 3];
//You can specify second parameter to filter recursively

$filtered = $container->filter('is_int', true);
```

Flip
----
```php
//Flips keys with values
$container->flip();
```

Map
----
```php
//Applies the callback to the Container items
$container->map(function($value)
{   
    $value *= 2;
});
```
Walk
----
```php
```