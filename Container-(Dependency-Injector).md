# What you get!
- Constructor Injection
- Method Injection
- Parameter to Class resolution
- Parameter Class binding
- Auto Resolution

# Lets check an Example

```php
// Sample test class
class TestClass
{
    public function __construct(Request $request, $id)
    {
        echo "TestClassConstructor $id \n";
    }

    public function getTestResult(FilterMe $filter, $bid)
    {
        echo "TestClassGTR \n";
        print_r($bid);
    }
}

// Sample Demo Class
class DemoClass
{
    const callOn = 'getTestResultX';

    public function __construct(Request $request)
    {
        echo "DemoClassConstructor \n";
    }

    public function getTestResult(FilterMe $filter)
    {
        echo "DemoClassGTR\n";
    }

    public function getTestResultX(FilterMe $filter)
    {
        echo "DemoClassGTRX\n";
    }
}

// Lets run
Container::registerClass(TestClass::class, ['id' => 12])
        ->registerMethod(TestClass::class, 'getTestResult', [])
        ->registerParamToClass('common', ['bid' => DemoClass::class])
        ->callMethod(TestClass::class);
```
**Lets see what is happening in our call.**
1. We provided class name in **registerClass** method. The 2nd parameter is list of parameter passable to constructor
2. We provided method name (2nd param) for the given class (1st param) along with passable parameter in 3rd in **registerMethod**
3. **registerParamToClass** taking variable name to Class resolver by type
4. **callMethod** just calling the class over pre-registered method (here _getTestResult_)

**What happened after we called?**
1. It tried to initialize `TestClass::class`.
2. Meanwhile it found Constructor parameters then Resolved The `Request` class. Afterwards it also passed the `id` parameter to $id
3. Class initialized
4. Afterwards, it checked for `getTestResult` method resolved the `FilterMe` class. Found `bid` parameter resolved it as `DemoClass::class`
5. Method initialized. **callMethod** will return the found result from the method.

# Now lets look into our available methods
We used static methods for initialize (as you have seen `Container::registerClass(...)`). Afterwards, you can pipe through till our finalizers are called.
### Initialize

#### `registerClass(string $class, array $parameters = [])`
Takes class name in first parameter and in 2nd parameter it will take the parameters as associative arrays for passing into constructor (if [`disableNamedParameter()`](#disablenamedparameter) is set, you can pass sequential array instead). The keys should be same as the parameter name.
if you don't need to pass any extra parameter in constructor, you can omit this.

#### `registerMethod(string $class, string $method, array $parameters = [])`
Class name, method name, parameters (associative array passing to method, The keys should be same as the parameter name, also if [`disableNamedParameter()`](#disablenamedparameter) is set, you can pass sequential array instead).
if you need only Class initialized object or don't need to pass any extra parameter in method and have `callOn` set up in class, you can omit this.

#### `registerClosure(string $closureAlias, Closure $function, array $parameters = [])`
Register a closure with custom alias (which can be used to call a specific closure later).

- Important: You can (or say _should_ in resolvable classes) define `const callOn` to let know the Container to resolve an specific method of that class. But it will be omitted if method is registered for that class using `registerMethod()`.

### Mix/Modify

#### `registerParamToClass(string $parameterType, array $parameterResource)`
Register _Parameter to Class_ resolver. Any parameter found matching the key name in `$parameterResource` and by type will be resolved and injected through. Possible values of `$parameterType`:
- constructor (will be resolved if found in any class constructor)
- method (will be resolved if found in any class method but not constructor)
- common (will be resolved in both constructor & method)

`$parameterResource` is an associative array formatted as:
```php
[
 'parameter_name' => 'reference_class_to_resolve',
 ... => ...
]
```

#### `allowPrivateMethodAccess()`
Calling this method will enable private method access (though it is strongly discouraged). Afterwards you can also call private method as well.

#### `disableNamedParameter()`
Parameter won't be resolved by name. Even you don't need to pass the parameter associative. Parameters will be resolved in sequence disregarding names.

### Finalize / Call the chain

#### `getInstance(string $class)`
Execute & Get the instance of `$class` after resolution.

#### `callMethod(string $class)`
Execute the method & get the return after resolution.

#### `callClosure(string|Closure $closureAlias)`
Execute the Closure & get the return after resolution.