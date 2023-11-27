## Value Types vs Reference Types:
### Value Types:
Stored directly in the memory location where the variable is declared.
* Examples include simple types like integers (int), floating-point numbers (float), and structures.
* When a value type is assigned to another variable or passed as a method parameter, **a copy of the value is made**.

### Life circle
1. **Creation**: Value types are typically created on the stack or, if part of a larger structure or class, as part of that containing object.
2. **Usage**: Value types are used directly where they are declared, and their lifetime is often limited to the scope in which they are defined.
3. **Copy Semantics**: When passed as a parameter or assigned to another variable, a copy of the value is made.
4. **Destruction**: Value types are automatically destroyed when they go out of scope. No explicit cleanup is required.

### Reference Types:
Store a reference to the memory location where the actual data is held.
* Examples include classes, arrays, interfaces, and strings.
* When a reference type is assigned to another variable or passed as a method parameter, **only the reference (memory address) is copied**, not the actual data.

### Life circle
1. **Creation**: Reference types are created on the heap using the `new` keyword.
2. **Usage**: Reference types are accessed through a reference variable, and their lifetime is not tied to a specific scope.
3. **Reference Semantics**: When passed as a parameter or assigned to another variable, the reference is passed, not the actual object.
4. **Destruction**: The garbage collector is responsible for reclaiming memory occupied by objects on the heap when there are no more references to them.
5. **Finalization** (Optional): If a class implements a finalizer (destructor), it may have some cleanup code that is executed before the object is reclaimed by the garbage collector.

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