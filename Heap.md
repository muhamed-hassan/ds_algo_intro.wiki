It's used to allocate memory at runtime of a size determined at runtime as dynamic arrays. 

Also it's used to allocate [composite data types](https://en.wikipedia.org/wiki/Composite_data_type) where a reference (pointer) is stored in the stack section having the memory-address of the allocated contents in the heap section.

### Allocating a dynamic array to the heap using `new`:

```
int *pointerVariableName = new int {1 , 2, 3, 4, 5};
```

### Deallocating from the heap using `delete`:

```
delete pointerVariableName;
```