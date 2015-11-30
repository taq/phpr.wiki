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