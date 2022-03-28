# Dynamic value store/retrieve made simple
Just include this trait in one of your class. And you can easily, store/retrieve values dynamically.

# How? What?
Simply include `use Overload` in your class (for example we assume the name **Request**). Now you lets see:
```php
$request = new Request();

// Set a value in dynamic name
$request->name = 'Storing myself!';

// Retrieve it
echo $request->name

// check existence
isset($request->name)

// even unset
unset($request->name)

```
