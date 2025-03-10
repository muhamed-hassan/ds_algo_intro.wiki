It's used to allocate memory at runtime of a size determined at runtime as dynamic arrays. 

Also it's used to allocate [composite data types](https://en.wikipedia.org/wiki/Composite_data_type) where a reference (pointer) is stored in the stack section having the memory-address of the allocated contents in the heap section.

## Allocating a dynamic array to the heap using `new`:

```
int *pointerVariableName = new int[5] {1 , 2, 3, 4, 5};
```

![Memory management in C++ on allocating composite data types in memory](https://github.com/user-attachments/assets/f9a81ef2-f2e8-4035-ad20-c7ea9051a76b)

## Deallocating from the heap using `delete`:

```
delete[] pointerVariableName; // reset the values in the allocated array
pointerVariableName = NULL; // clearing the pointer to NULL for future use if any
```

![Memory management in C++ on deallocating composite data types from memory](https://github.com/user-attachments/assets/3626e6f0-2a03-4a96-a021-59e5d9c71d17)

