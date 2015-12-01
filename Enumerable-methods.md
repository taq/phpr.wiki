# Enumerable

The `Enumerable` module is a PHP trait to use with collections like arrays, strongly based on the Ruby's [Enumerable](http://ruby-doc.org/core-2.2.3/Enumerable.html) module. All the samples here are based on the `PHPR Collection` class.

As `Collection` extends PHP's [PHP's ArrayAccess](http://php.net/manual/pt_BR/class.arrayaccess.php), we can access the `Collection` results the same way as regular arrays:

```php
$col = new PHPR\Collection(["one", "two", "three"]);
echo $col[0]."\n";
echo $col[1]."\n";
echo $col[2]."\n";
```

## each

Use it like using `foreach`, but on a functional way.

```php
$col = new PHPR\Collection(["one", "two", "three"]);

// no associative
$col->each(function($e) {
    echo "$e\n";
});

// associative
$col->each(function($key, $val) {
    echo "$key = $val\n";
});
```

Output:
```
one
two
three

0 = one
1 = two
2 = three
```

## includes

Check if a value is present in collection.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
echo "one is ".($col->includes("one") ? "" : "NOT")."present in collection\n";
echo "four is ".($col->includes("four") ? "" : "NOT ")."present in collection\n";
```

Output:
```
one is present in collection
four is NOT present in collection
```

## sort

Sort the collection.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
var_dump($col->sort()->values());
```

Output:
```
array(3) {
  [0] =>
  string(3) "one"
  [1] =>
  string(5) "three"
  [2] =>
  string(3) "two"
}
```

## min and max

Find the minimum and maximum values in the collection.

```php
$col = new PHPR\Collection(["one", "two", "three"]);

echo "Min is {$col->min()}\n";
echo "Max is {$col->max()}\n";
```

Output:
```
Min is one
Max is two
```

## select

Select the collection elements when the function returns true.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
$rst = $col->select(function($e) {
    return strlen($e) > 3;
});
var_dump($rst->values());
```

Output:
```
array(1) {
  [0] =>
  string(5) "three"
}
```

For non-associative arrays, `select` keeps the new collection element order based on 0, different from PHP's `array_filter`:

```php
// PHP array_filter
$filtered = array_filter($col->values(), function($e) {
    return strlen($e) > 3;
});
var_dump($filtered);
```
Is returned one array with its index held as the same index as the original array, `2`. This can be confusing, because you have an one element array where you can reach the only element using 2! So, `select` delivers no surprises on the collection returned.

## reject

Reject the collection elements when the function returns true.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
$rst = $col->reject(function($e) {
    return strlen($e) <= 3;
});
var_dump($rst->values());
```

Output:
```
array(1) {
  [0] =>
  string(5) "three"
}
```

As `select`, for non-associative arrays, `reject` keeps the new collection element order based on 0

## map

Transform collection elements with a function.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
$rst = $col->map(function($e) {
    return strrev($e);
});
var_dump($rst->values());
```

Output:
```
array(3) {
  [0] =>
  string(3) "eno"
  [1] =>
  string(3) "owt"
  [2] =>
  string(5) "eerht"
}
```

## all

Check if all collection elements are true, applied to the function.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
echo "all elements are larger than 2 chars? ".($col->all(function($e) { return strlen($e) > 2; }) ? "YES" : "NO")."\n";
echo "all elements are larger than 3 chars? ".($col->all(function($e) { return strlen($e) > 3; }) ? "YES" : "NO")."\n";
```

Output:
```
all elements are larger than 2 chars? YES
all elements are larger than 3 chars? NO
```

## any

Check if any collection element are true, applied to the function.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
echo "any elements larger than 2 chars? ".($col->all(function($e) { return strlen($e) > 2; }) ? "YES" : "NO")."\n";
echo "any elements larger than 3 chars? ".($col->all(function($e) { return strlen($e) > 4; }) ? "YES" : "NO")."\n";
```

Output:
```
any elements larger than 2 chars? YES
any elements larger than 3 chars? NO
```

## partition

Split a collection in two, the first one with all the elements that returned true applied to the function, the last one with all that returned false.

```php
$col  = new PHPR\Collection([1, 2, 3, 4, 5]);
$cols = $col->partition(function($e) {
    return $e % 2 == 0;
});

echo "even numbers:\n";
var_dump($cols[0]->values());

echo "odd numbers:\n";
var_dump($cols[1]->values());
```

Output:
```
even numbers:
array(2) {
  [0] =>
  int(2)
  [1] =>
  int(4)
}
odd numbers:
array(3) {
  [0] =>
  int(1)
  [1] =>
  int(3)
  [2] =>
  int(5)
}
```

## inject

Reduces collection values to a single result. Can have an initial value (after the function) and the function must have as parameters an `memo`, which will store the reduction value and a `value` where each element will be passed as an argument.

```php
$col = new PHPR\Collection([1, 2, 3, 4, 5]);
echo "sum is ".$col->inject(function($memo, $value) { return $memo + $value; })."\n";
echo "sum is ".$col->inject(function($memo, $value) { return $memo + $value; }, 10)."\n";
```

Output:
```
sum is 15
sum is 25
```

## find

Find the first element where the function returns true.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
$rst = $col->find(function($e) {
    return preg_match('/^t/', $e);
});
var_dump($rst);
```

Output:
```
string(3) "two"
```

## groupBy

Group the collection values based on the returned function value.

```php
$col = new PHPR\Collection(["one", "two", "three"]);
var_dump($col->groupBy(function($e) { 
   return strlen($e); 
}));
```

Output:
```
array(2) {
    [3] =>
    array(2) {
      [0] =>
      string(3) "one"
      [1] =>
      string(3) "two"
    }
    [5] =>
    array(1) {
      [0] =>
      string(5) "three"
    }
}
```