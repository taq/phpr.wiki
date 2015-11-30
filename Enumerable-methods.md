# Enumerable

The `Enumerable` module is a PHP trait to use with collections like arrays, strongly based on the Ruby's [Enumerable](http://ruby-doc.org/core-2.2.3/Enumerable.html) module. All the samples here are based on the `PHPR Collection` class.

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

## Sort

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

## Min and max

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