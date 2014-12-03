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
Bool Helpers
-----
Empty
```php
$container->isEmpty();
$container->isNotEmpty();
```
Associative
```php
$container->isAssoc();
$container->isNotAssoc();
```
Multi-dimensional
```php
$container->isMulti();
$container->isNotMulti();
```
Changed
```php
$container->isChanged();
$container->isNotChanged();
```
Push
-----
Adds new value to the end
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->push('value');
//`$container`
//['foo', ['bar' => 'foobar'], 'baz', 'value']
```
Or specify key to push 
```php
//if key is array or Container value will be pushed inside, otherwise it will be overwritten
$container->push('value', 1);
//`$container`
//['foo', ['bar' => 'foobar', 'value'], 'baz']
```
Pop
----
Returns and removes last value
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$pop = $container->pop();
//`$container`
//['foo', ['bar' => 'foobar']]
// $pop = 'baz'
```
Unshift
-----
Adds new value to the front
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->unshift('value');
//`$container`
//['value','foo', ['bar' => 'foobar'], 'baz']
```
Shift
-----
Returns and removes first value 
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$shift = $container->shift();
//`$container`
//[['bar' => 'foobar'], 'baz']
//$shift = 'foo'
```
Find value
----
Searches for a given value and returns the corresponding key if successful or false otherwise
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$key = $container->find('baz');
//$key = 2
```
Has
----
Checks if Container has value
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$bool = $container->has('foo');
//$bool = true
```
Has key
----
Checks if Container has key
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$bool = $container->hasKey('item');
//$bool = false
```
First key
-----
Get first key
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$firstKey = $container->firstKey();
//$firstKey = 0
```
Last key
----
Get last key
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$lastKey = $container->lastKey();
//$lastKey = 2
```
First value
----
Get first value and assign to Container (useful for chaining)
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->first()
//`$container`
//['foo']
```
Or return first value
```php
$first = $container->first(true);
//$first = 'foo'
```
Last value
----
Get last value and assign to Container (useful for chaining)
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->last();
//`$container`
//['baz']
```
Or return last value
```php
$last = $container->last(true);
//$last = 'baz'
```
Unique
----
Remove duplicated values
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz', 'baz'];
$container = new Container($array);

$container->unique();
//`$container`
//['foo', ['bar' => 'foobar'], 'baz']
```
Keys
----
Returns keys wrapped in new Container
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$keys = $container->keys();
//`$keys`
//[0, 1, 2]
```
Values
----
Returns values wrapped in new Container
```php
$array     = [2 => 'foo', 5 => ['bar' => 'foobar'], 10 => 'baz'];
$container = new Container($array);

$values = $container->values();
//`$values`
//['foo', ['bar' => 'foobar'], 'baz']
```
Keys and values divided
-----
Returns new Container with keys and values divided in two arrays 'keys' and 'values'
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$divided = $container->divide();
//`$divided`
//[
//  'keys'   => [0, 1, 2], 
//  'values' => ['foo', ['bar' => 'foobar'], 'baz']
//]
```
Shuffle
-----
Shuffles items
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->shuffle();
//`$container`
//[['bar' => 'foobar'], 'foo', 'baz']
```
Implode
----
Container will flatten all items and return imploded string with whitespace delimiter by default
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$string = $container->implode();
//$string = 'foo foobar baz'
```
You can specify delimiter
```php
$string = $container->implode(',');
//$string = 'foo,foobar,baz'
```
Combine
----
Replaces keys or values with given array
You can specify what to combine 'keys' or 'values' with the second argument. 
Length of the first parameter should match Container length
```php
$array     = ['foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->combine(['key_1', 'key_2', 'key_3'], 'keys');
//`$container`
//[
//  'key_1' => 'foo', 
//  'key_2' => ['bar' => 'foobar'], 
//  'key_3' => 'baz'
//]
```
Or values
```php
$container->combine(['value_1', 'value_2', 'value_3'], 'values');
//`$container`
//[
//  0 => 'value_1', 
//  1 => 'value_2', 
//  2 => 'value_3'
//]
```
Filter
-----
Filters items with callback,
returns new Container with filtered items
```php
$array     = ['foo', 1, 3, ['bar' => 'foobar', 23], 'baz'];
$container = new Container($array);

$filtered = $container->filter('is_int');
//$filtered = [1, 3];
```
You can specify second parameter to filter recursively
```php
$filtered = $container->filter('is_int', true);
//$filtered = [1, 3, 23];
```
Flip
----
Flips keys with values
```php
$array     = ['foo', 'baz'];
$container = new Container($array);

$container->flip();
//`$container`
//['foo' => 0, 'baz' => 1]
```
Each
----
Traverses items
```php
$array     = ['foo', 'bar', 'baz'];
$container = new Container($array);

$string = '';
$container->each(function($value) use(& $sum)
{
    $string .= ($value === 'bar') ? ' this is' : " $value";
});
//$string = 'foo this is baz'
```
Map
----
Applies the callback to the Container items
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->map(function($value)
{   
    $value *= 2;
});
```
Walk
----
Apply a user function to every Container item
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

//You can specify second parameter to walk recursive
//and third to add data to the third parameter of user function 
$data = 'Value';
$this->walk(function (& $item, $key, $data)
{
    $item = "$data: $item";

}, false, $data);
```
Merge
----
Merges array or Container
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->merge(['foo','bar']);
//You can specify exact key to merge with the second parameter
$container->merge(['foo','bar'], 'first');
```
Pad
----
Increases Container length with specified value
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$increase_size = 4;
$container->pad($increase_size, 'value');
```
Random
------
Returns one or more random keys from Container
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$random_key = $container->rand();
//Set quantity of keys you want
$random_array_of_keys = $container->rand(4);
```
Cut
----
Cuts a slice of the Container
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

//You can return result or assign to Container with the forth parameter
$container->cut($offset, $length, $preserve_keys, $set);
```
Encrypt
----
Compresses and encrypts Container items
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->encrypt();
``` 
Decrypt
----
Uncompresses and decrypts Container items
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->decrypt();
```
Forget
----
Unsets by key or value
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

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
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->clear();
```
Reverse
----
Reverses Container items
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$container->reverse();
```
All
---
Returns all items
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$items = $container->all();
```
Copy
---
Returns copy of Container
```php
$array     = ['foo', 'foo', ['bar' => 'foobar'], 'baz'];
$container = new Container($array);

$copy = $container->copy();
```
Take
---
Assigns inner value to Container
```php
$array     = ['foo', ['bar' => 'foobar'], 'bar' => 'baz'];
$container = new Container($array);
$container->take('bar');
//`$container`
//['baz']
```
Except
---
Returns copy of Container except given offset value
```php
$array     = ['foo', 'bar' => ['bar' => 'foobar']];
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
Intersect
---
Returns computed intersection in new Container
```php
$array     = ['foo', ['bar' => 'foobar', 'key' => 'value'], ['bar' => 'baz']];
$container = new Container($array);
$container->intersect(['foo']);
//You can specify second argument to additional index check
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