# Why?
It may be not common for everyone but for some of us, where we faced that we need an array to be used as object or vice versa. Obviously for different scenario. Also there is some use cases where a method only available to object or another method available to only array.

# Uses
Simply define a variable like 

```php
$myVariable = new Arrject($myVariable);
```
And you are good to go!

# What is available for me?

All the methods implemented by **ArrayAccess, Iterator, Countable, JsonSerializable** and some additional methods to satisfy & provide several other functionality (like dynamic value set/unset etc.)!