# Wanna limit your class initializations? Lets do it, differently!
Just think you can call your class any here, take instance but without any global record manager as you see fit.

# Lets understand with example
#### Define some class with each available trait
```php
class Singleton {
 use Single;
}
class Limiton {
 use Limit;
}
class Multiton {
 use Multi;
}
class Required {
 use Requirement;
}
```
#### Initializing these classes will now produce Error, so we have to use them differently
```php
// Singleton will return same instance over and over, once defined
$sgi = Singleton::getInstance();

// Multiton will return instance by given key name (1st parameter). Same instance will be return for same name
$mgi = Multiton::getInstance('instanceName');

// Limiton will give instance like Multiton except it will create instance upto a limit count (default 2)
$lgi = Limiton::getInstance('instanceName');
$lgi->setLimit(5); // changing limit count

// Singleton with requirements binding
$rgi = Required::getInstance([
	'extensions' => [ // Extension list
		'curl',
		'mbstring'
	],
	'classes' => [ // Class names (with namespaces)
		'Directory',
		'IteratorIterator'
	]
]);

```
#### Well I wanna apply requirements in other example as well
No problem that covered as well! `getInstance` method in **Single, Multi, Limit** accepts one (more) parameter where you can send the requirement array as well.
```php
$sgi = Singleton::getInstance([
	'extensions' => [ // Extension list
		'curl',
		'mbstring'
	],
	'classes' => [ // Class names (with namespaces)
		'Directory',
		'IteratorIterator'
	]
]);
```