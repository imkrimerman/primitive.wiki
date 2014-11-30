#Construct
Container can be constructed from array, json or file (json or serialized array)

`project/source.json`
```json
{
  "item": "someItem",
  "other": "otherItem",
  "nested": {
    "some": "thing"
  }
}
```
`project/file.php`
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
$containerFromFile  = new Container('source.json');
```
or use short syntax
```php
$containerEmpty     = a();
$containerFromArray = a($array);
$containerFromJson  = a($json);
$containerFromFile  = a('source.json');
``` 