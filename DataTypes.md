A datatype can be of the following forms:
- `int.<bits>`: signed integer of size `<bits>`
- `uint.<bits>`: unsigned integer of size `<bits>`
- `float.<bits>`: floating point number of size `<bits>`, uses the floating point format of the current architecture
- `ptr`: pointer, equivalent to `int.<x>` where `x` is the size of a pointer in bits on the current architecture

The purposes of this type system are:
- making the concept of pointer cross-platform, regardless of the actual size of a pointer
- distinguishing between floating point operations and integer operations in a cross-platform manner