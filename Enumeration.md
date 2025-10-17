![57084-mountains-clouds-landscapes-nature-snow-trees-skies-snowy-mountains-mountain-view](https://github.com/user-attachments/assets/d892e11d-482f-454e-9c41-1eb3b7c94e78)

An enumeration is a distinct type whose value is restricted to a range of values, which may include several explicitly named constants ("enumerators").

The values of the constants are values of an integral type known as the underlying type of the enumeration.

***

### Syntax:

`enum enumName { enumerator1, enumerator2, ... }`

Each enumerator becomes a named constant of the enumeration's type (that is, name), visible in the enclosing scope, and can be used whenever constants are required.

A constant shall be written in an uppercase form.

***

### Example:

```
enum Color { RED, GREEN, BLUE };
Color color = RED;
 
switch(color)
{
    case RED: 
      cout << "red\n";   
      break;
    case GREEN: 
      cout << "green\n"; 
      break;
    case BLUE: 
      cout << "blue\n";  
      break;
    default:
      cout << "Color is undefined\n";
}
```

Each enumerator is associated with a value of the underlying type. When initializers are provided in the enumerator-list, the values of enumerators are defined by those initializers. If the first enumerator does not have an initializer, the associated value is zero. For any other enumerator whose definition does not have an initializer, the associated value is the value of the previous enumerator plus one.