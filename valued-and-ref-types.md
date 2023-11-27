## Value Types vs Reference Types:
### Value Types:

Stored directly in the memory location where the variable is declared.
* Examples include simple types like integers (int), floating-point numbers (float), and structures.
* When a value type is assigned to another variable or passed as a method parameter, **a copy of the value is made**.
### Reference Types:

Store a reference to the memory location where the actual data is held.
* Examples include classes, arrays, interfaces, and strings.
* When a reference type is assigned to another variable or passed as a method parameter, **only the reference (memory address) is copied**, not the actual data.

## Stack vs Heap:

### Stack:
* Memory is managed in a last-in, first-out (LIFO) fashion.
* Used for storing local variables and managing method call information (e.g., method call stack).
* Lightweight and fast allocation and deallocation.
* Size is limited, and memory is automatically reclaimed when the variable goes out of scope.

### Heap:
* Memory is managed more flexibly, and the programmer must explicitly allocate and deallocate memory.
* Used for storing objects whose lifetime is not limited to a particular scope.
* Allocated memory must be explicitly deallocated to avoid memory leaks.
* Slower allocation and deallocation compared to the stack.