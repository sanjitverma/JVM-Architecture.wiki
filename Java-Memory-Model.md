PermGen: The permanent generation consists mostly of class declarations loaded and stored into PermGen. This includes the name and fields of the class, methods with the method bytecode, constant pool information, object arrays and type arrays associated with a class and Just In Time compiler optimizations.

For solving perm-gen issue for different scenario, refer to https://plumbr.eu/outofmemoryerror/permgen-space


Permanent Generation that contains
1)the method area
2)interned strings

The Method area consists of the following data:
The method area stores per-class information such as:
**Classloader Reference**
**Run Time Constant Pool**
Numeric constants
Field references
Method References
Attributes
**Field data(Per field)**
Name
Type
Modifiers
Attributes
**Method data(Per method)**
Name
Return Type
Parameter Types (in order)
Modifiers
Attributes
**Method code(Per method)**
Bytecodes
Operand stack size
Local variable size
Local variable table
Exception table
Per exception handler
Start point
End point
PC offset for handler code
Constant pool index for exception class being caught