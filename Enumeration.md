An enumeration is a distinct type whose value is restricted to a range of values, which may include several explicitly named constants ("enumerators").

The values of the constants are values of an integral type known as the underlying type of the enumeration.

***

### Syntax:

`enum enumName { enumerator1, enumerator2, ... }`

Each enumerator becomes a named constant of the enumeration's type (that is, name), visible in the enclosing scope, and can be used whenever constants are required.

***

### Example:

```
enum Color { red, green, blue };
Color r = red;
 
switch(r)
{
    case red: 
      std::cout << "red\n";   
      break;
    case green: 
      std::cout << "green\n"; 
      break;
    case blue: 
      std::cout << "blue\n";  
      break;
}
```

Each enumerator is associated with a value of the underlying type. When initializers are provided in the enumerator-list, the values of enumerators are defined by those initializers. If the first enumerator does not have an initializer, the associated value is zero. For any other enumerator whose definition does not have an initializer, the associated value is the value of the previous enumerator plus one.