## Documentation
The usage is very simple and straightfoward, lets see:

### Table of contents
* [Declaration](https://github.com/mstevz/collection/wiki/Documentation#declaration)
* [Add](https://github.com/mstevz/collection/wiki/Documentation#add)
    * [Array operator](https://github.com/mstevz/collection/wiki/Documentation#add-with-array-operator)
    * [add()](https://github.com/mstevz/collection/wiki/Documentation#add-function)
* [Remove](https://github.com/mstevz/collection/wiki/Documentation#remove)
    * [remove()](https://github.com/mstevz/collection/wiki/Documentation#remove-function)
    * [php unset()]()
    * [clear()](https://github.com/mstevz/collection/wiki/Documentation#clear-function)
* [Update](https://github.com/mstevz/collection/wiki/Documentation#update)
    * [Array operator]()
    * [update()](https://github.com/mstevz/collection/wiki/Documentation#update-function)
* [Search](https://github.com/mstevz/collection/wiki/Documentation#search)
    * [Array operator]()
    * [get()](https://github.com/mstevz/collection/wiki/Documentation#get-function)
    * [find()](https://github.com/mstevz/collection/wiki/Documentation#find-function)
    * [getAll()](https://github.com/mstevz/collection/wiki/Documentation#getall-function)
    * [indexOf()](https://github.com/mstevz/collection/wiki/Documentation#indexof-function)
    * [keyOf()](https://github.com/mstevz/collection/wiki/Documentation#keyof-function)
    * [offsetExists()](https://github.com/mstevz/collection/wiki/Documentation#offsetexists-function)
    * [getOffsets()](https://github.com/mstevz/collection/wiki/Documentation#getoffsets-function)
    * [count()](https://github.com/mstevz/collection/wiki/Documentation#count-function)
* [Iterate](https://github.com/mstevz/collection/wiki/Documentation#iterate)
    * [each()](https://github.com/mstevz/collection/wiki/Documentation#each-function)
    * [php foreach](https://github.com/mstevz/collection/wiki/Documentation#using-foreach)
* [Serialize](https://github.com/mstevz/collection/wiki/Documentation#serialize)
    * [serialize()](https://github.com/mstevz/collection/wiki/Documentation#serialize-function)
    * [unserialize()](https://github.com/mstevz/collection/wiki/Documentation#unserialize-function)
* [Json](https://github.com/mstevz/collection/wiki/Documentation#json)
    * [toJson()](https://github.com/mstevz/collection/wiki/Documentation#tojson-function)
    * [fromJson()](https://github.com/mstevz/collection/wiki/Documentation#fromjson-function)
    * [php json_encode](https://github.com/mstevz/collection/wiki/Documentation#using-json_encode)

### _Declaration_
```php
$friendsAge = new Collection();
```

### _Add_
Collection provides 2 methods for adding data. 

* By array operator.
* By function.

When using collection ``` add ``` function, you can chain functions. 

##### Add with Array Operator
```php
// By Array Operator.
$friendsAge["andrew"] = 23;
$friendsAge["bob"] = 28;
$friendsAge["carl"] = 26;
```

##### ``` add ``` function
```php
// You can chain functions.
$friendsAge->add("diana", 23)
           ->add("earl", 18)
           ->add("frank", 26);
```

### _Remove_
To delete data you can use 3 ways: 
* Collection ``` remove ``` function.
* Php ``` unset ``` function.
* Collection ``` clear ``` function. 

##### Remove with Array Operator
```php
unset($friendsAge["franklin"]);
```

##### ``` remove ``` function
```php
// You can chain functions.
$friendsAge->remove("joey")
           ->remove("andrew");
```

##### ``` clear ``` function
```php
// Clear entire collection
$friendsAge->clear();
```

### _Update_
Whenever you want to update a value in your collection you can do it with two different ways:
* By array operator.
* By function

<i>Note: When you use ``` update ``` function, if the key doesnt exist, this one will be added to your collection.</i>

##### Update with Array Operator
```php
$friendsAge["franklin"] = 20;
```

##### ``` update ``` Function
```php
// With associative key access.
$friendsAge->update("franklin", 20);

// With index access. update(index, value);
$friendsAge->update(3, 48);
```

### _Search_

##### Search with Array Operator
```php
$friendsAge["franklin"];
```

##### ``` get ``` function
```php
// Using associative key.
$friendsAge->get("franklin");

// Using index.
$friendsAge->get(1);
```
##### ``` find ``` function
```php
/* This function accepts a callable with two parameters $key and $value. 
   You can map the return with a boolean value to get specific value.
*/

$mySpecificValue = $friendsAge->find(function($key, $value){
    return ($value == '20'); // returns the first value thats equals to '20'.
});

$mySpecificValue = $friendsAge->find(function($key, $value){
    return ($key == 'earl' || $key == 'john'); // returns the first one of the two values.  
});
```
##### ``` getAll ``` function
```php
// Returns an array with collection values.
$valuesArray = $friendsAge->getAll();
```
##### ``` indexOf ``` function
```php
// Returns the index of the given associative key.
$index = $friendsAge->indexOf("franklin");
```
##### ``` keyOf ``` function
```php
// Returns the associative key of the given index.
$key = $friendsAge->keyOf(2);
```
##### ``` offsetExists ``` function
```php
// Returns true or false if the offset exists.

// With associative key
$friendsAge->offsetExists("franklin");

// With index 
$friendsAge->offsetExists(1);
```

##### ``` getOffsets ``` function
```php
// Returns all associative keys
$keys = $friendsAge->getOffsets();
```

##### ``` count ``` function
```php
// Get the number of elements in your collection.
$size = $friendsAge->count();
```

### _Iterate_

##### ``` each ``` function
```php
/* This function accepts as argument a callable object. 
   This callable object contains 2 parameters, one for the offset and the other for the value.
   If you return anything inside the callable, you will receive those values back stored in a array.
*/
$myReturnedValuesArray = $friendsAge->each(function($key, $value){
    return "{$key} is {$value} old!";
});
```

##### Using foreach
```php
foreach($friendsAge as $friend => $age){
    echo "{$friend} is {$age} old!";
}
```

### _Serialize_

##### ``` serialize ``` function
```php
$value = $friendsAge->serialize();
```

##### ``` unserialize ``` function
```php
$friendsAge->unserialize($value);
```

### _Json_

##### ``` toJson ``` function
```php
$json = $friendsAge->toJson();
```

##### ``` fromJson ``` function
```php
$friendsAge->fromJson($json);
```

##### Using json_encode
```php
$json = json_encode($friendsAge);
```
