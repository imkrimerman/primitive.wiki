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
Helpers
-----
```php
//Emtpy
$container->isEmpty();
$container->isNotEmpty();
//Associative
$container->isAssoc();
$container->isNotAssoc();
//Multi-dimensional
$container->isMulti();
$container->isNotMulti();
```
Push
-----
Adds new value to the end
```php
$container->push('value');
//or specify key to push 
//if key is array or Container value will be pushed inside
$container->push('value', 'nested');
```
Pop
----
Returns and removes last value
```php
$pop = $container->pop();
```
Unshift
-----
Adds new value to the front
```php
$container->unshift('value');
```
Shift
-----
Returns and removes first value 
```php
$shift = $container->shift();
```
Find value
----
Searches for a given value and returns the corresponding key if successful or false otherwise
```php
$key = $container->find('someValue');
```
Has
----
Checks if Container has value
```php
$bool = $container->has('someItem');
```
Has key
----
Checks if Container has key
```php
$bool = $container->hasKey('item');
```
First key
-----
Get first key
```php
$firstKey = $container->firstKey();
```
Last key
----
Get last key
```php
$lastKey = $container->lastKey();
```
First value
----
Get first value and assign to Container (useful for chaining)
```php
$container->first()
//or return first value
$first = $container->first(true);
```
Last value
----
Get last value and assign to Container (useful for chaining)
```php
$container->last()
//or return last value
$last = $container->last(true);
```
Unique
----
Remove duplicated values
```php
$container->unique();
```
Keys
----
Get keys
```php
$keys = $container->keys();
```
Values
----
Get values
```php
$values = $container->values();
```
Keys and values divided
-----
Returns new Container with keys and values divided in two arrays 'keys' and 'values'
```php
$divided = $container->divide();
```
Shuffle
-----
Shuffles items
```php
$container->shuffle();
```
Implode
----
Container will flatten all items and implode them with whitespaces by default
```php
$string = $container->implode();
//You can specify delimiter
$string = $container->implode(',');
```
Chunk
----
Returns split Container into chunks each wrapped with new Container
```php
$size = 3;
$chunked = $container->chunk($size);
```
Combine
----
Replaces keys or values with given array
You can specify what to combine 'keys' or 'values' with the second argument. 
Length of the first parameter should match Container length
```php
//If you have Container with 2 items
$container->combine(['key_1', 'key_2'], 'keys');
//or
$container->combine(['value_1', 'value_2'], 'values');
```
Filter
-----
Filters items with callback
Returns new Container with filtered items
```php
[1, 2, 3, 'foo'];

$filtered = $container->filter('is_int');
//Result [1, 2, 3];

//You can specify second parameter to filter recursively
$filtered = $container->filter('is_int', true);
```

Flip
----
Flips keys with values
```php
$container->flip();
```
Each
----
Traverses items
```php
$sum = 100;
$this->each(function($value) use(& $sum)
{
    $sum -= $value;
});
```
Map
----
Applies the callback to the Container items
```php
$container->map(function($value)
{   
    $value *= 2;
});
```
Walk
----
Apply a user function to every Container item
```php
//You can specify second parameter to walk recursive
//and third to add data to the third parameter of user function 
$data = 'Value';
$this->walk(function (& $item, $key, $data)
{
    $item = "$prefix: $item";

}, false, $data);
```
Merge
----
Merges array or Container
```php
$container->merge(['foo','bar']);
//You can specify exact key to merge with the second parameter
$container->merge(['foo','bar'], 'first');
```
Pad
----
Increases Container length with specified value
```php
$increase_size = 4;
$container->pad($increase_size, 'value');
```
Random
------
Returns one or more random keys from Container
```php
$random_key = $container->rand();
//Set quantity of keys you want
$random_array_of_keys = $container->rand(4);
```
Cut
----
Cuts a slice of the Container
```php
//You can return result or assign to Container with the forth parameter
$container->cut($offset, $length, $preserve_keys, $set);
```
Encrypt
_____
Compresses and encrypts Container items
```php
$container->encrypt();
``` 
Decrypt
----
Uncompresses and decrypts Container items
```php
$container->decrypt();
```
Forget
----
Unsets by key or value
```php
$container->forget(3);
//Or value
$container->forget('item', true);
```
Save
----
Creates Container shadow 
```php
$container->save();
```
Revert
----
Reverts Container from shadow
```php
$container->revert();
```
Clear
----
Clears container
```php
$container->clear();
```
Reverse
----
Reverses Container items
```php
$container->reverse();
```
All
---
Returns all items
```php
$items = $container->all();
```
Copy
---
Returns copy of Container
```php
$copy = $container->copy();
```
Take
---
Assigns inner value to Container
```php
$array     = ['foo', ['bar' => 'foobar']];
$container = new Container($array);
$container->take('bar');
//`$container`
//['bar' => 'foobar']
```
Except
---
Returns copy of Container except given offset value
```php
$array     = ['foo', ['bar' => 'foobar']];
$container = new Container($array);
$except    = $container->except('bar');
//`$except`
//['foo']
```
Rest
---
Returns specified quantity of items
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);
$container->rest(2);
//`$container`
//['foo', ['bar' => 'foobar']]
```
Flatten
----
Flattens items
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);
$container->flatten();
//`$container`
//['foo', 'foobar', 'baz']
```
Truly
---
Removes all not true items from Container (null, '', false, 0)
```php
$array     = ['', ['bar' => ''], 'baz'];
$container = new Container($array);
$container->truly();
//`$container`
//[['bar' => ''], 'baz']

//Or you can specify second argument to make it recursive
$container->truly(true);
//`$container`
//['baz']
```
Pull
---
Pulls all items recursively by key
```php
$array     = ['foo', ['bar' => 'foobar'], 'bar' => 'baz'];
$container = new Container($array);
$container->pull('bar');
//`$container`
//['foobar', 'baz']
```
Where
---
Finds and assigns all items that match condition (key or key value pairs)
```php
$array     = ['foo', ['bar' => 'foobar', 'key' => 'value'], ['bar' => 'baz']];
$container = new Container($array);

$container->where('bar');
//`$container`
//[ 
//  1 => ['bar' => 'foobar', 'key' => 'value'], 
//  2 => ['bar' => 'baz']
//]

//Or

$container->where(['bar' => 'foobar']);
//`$container`
//[1 => ['bar' => 'foobar', 'key' => 'value']]

//Or even

$container->where(['bar' => 'foobar', 'key' => 'value']);
//`$container`
//[1 => ['bar' => 'foobar', 'key' => 'value']]

//You can specify second parameter to turn off preserving keys
//If keys match last item will be assigned
$container->where('bar', true);
//`$container`
//[ 
//  0 => ['bar' => 'foobar', 'key' => 'value'], 
//  1 => ['bar' => 'baz']
//]
```
Find where
---
Returns first item that matches condition
```php
$array     = ['foo', ['bar' => 'foobar', 'key' => 'value'], ['bar' => 'baz']];
$container = new Container($array);

$found = $container->findWhere('bar');
//`$found`
//['bar' => 'foobar', 'key' => 'value']
```
Without
---
Recursively removes values by key from Container
```php
$array     = ['foo', ['bar' => 'foobar', 'key' => 'value'], ['bar' => 'baz']];
$container = new Container($array);

$container->without('bar');
//`$container`
//['foo', ['key' => 'value'], []]
```
Line keys
---
Resets keys to indexes from 0
```php
$array     = ['someKey' => 'foo', ['bar' => 'foobar', 'key' => 'value'], 'otherKey' => ['bar' => 'baz']];
$container = new Container($array);

$container->lineKeys();
//`$container`
//[0 => 'foo', 1 => ['bar' => 'foobar', 'key' => 'value'], 2 => ['bar' => 'baz']]
```
