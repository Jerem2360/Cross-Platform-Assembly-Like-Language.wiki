Welcome to the *Cross-Platform Assembly-Like Language* (CroPALL) wiki.


A program in CroPALL is a sequence of statements, as described below.

# The import statement

This statement makes symbols from the provided file available to the program.
The file can be another source file, an object file or a static library.
The name `"c"` automatically resolves to the C standard library for the target platform.

Example:

```
from "c" import fopen fread fclose;
```

For now, the file is not accessed, and just leads to the generated assembly importing the given symbols. However symbols might be checked for by the compiler at compile time sometime in the future.


# The code block statement

This statement defines a block where [CPU instructions](https://github.com/Jerem2360/Cross-Platform-Assembly-Like-Language/wiki/CPU-instructions) can go. 

It may optionally have:
- [attributes](https://github.com/Jerem2360/Cross-Platform-Assembly-Like-Language/wiki/Attributes)
- a name (in which case it becomes a function)
- parameters (requires a calling convention to be selected in the attributes)
- a return type (requires a calling convention to be selected in the attributes)

A symbol that is defined just before a code block points to the beginning of that code block.
If the code block has a name, a symbol is generated with the block's name pointing to the beginning 
of that code block.
Each parameter is assigned a register following the rules of the calling convention that the code block uses.

Code blocks that use a calling convention may have additional assembly instructions inserted at their start and end to comply with the calling convention.

A code block is guaranteed to preserve the caller's registers if and only if it defines a calling convention and
it is called with that same calling convention. This is done by pushing the appropriate registers to the stack.

Symbol and function names can be surrounded in backticks `` ` `` in order to include special characters. For now, what characters are allowed depends on the assembler.

Examples:
```
fn [callconv] add($a: int.32, $b: int.32) -> int.32 {
    result <- $a;
    result += $b;
}
```

```
fn msg {
    call [callconv] puts(message);
}
```

Other statements cannot appear inside a code block.


# The data statement

This statement defines static data for the program. That data has a [type](https://github.com/Jerem2360/Cross-Platform-Assembly-Like-Language/wiki/DataTypes) and optionally a value which can be a [string literal](https://github.com/Jerem2360/Cross-Platform-Assembly-Like-Language/wiki/String-literals) or any of the [constant operands](https://github.com/Jerem2360/Cross-Platform-Assembly-Like-Language/wiki/Instruction-operands#constants) (except for local labels).
If the value is a string literal, the type of the data becomes the type of each character of the 
string.

[coming soon] Uninitialized data can take the form of an array by providing a size in square brackets as in:

`data int.32[10];  // array of 10 32-bit integers`

Examples:
```
    data int.8 "Hello World!";
```

```
    data float.32 3.14159;
```

# The entry point statement

This statement defines the code block that will be first executed when the program begins execution. It cannot have a name, attributes, parameters or a return type.

Example:

```
entry {
    call puts(entry_msg);
}
```


# The include statement

This statement includes the binary content of a file into the program.

Example:
```
sym picture:
    include "myphoto.png";
```

# The symbol statement

This statement defines a symbol with the provided name, pointing at the next byte of the program. Symbols are of type `ptr`.

Symbol and function names can be surrounded in backticks `` ` `` in order to include special characters. For now, what characters are allowed depends on the assembler.

Example:
```
sym message:
    data int.8 "Hello World!\0";

sym pointer:
    data ptr message;    // the symbol "pointer" points to a pointer that itself points to the first character of our message
```

# The section statement

This statement defines the beginning of a segment of the program. Whether these are required depends on the environment.

Example:
```
section .data:  // the data segment stores the data needed by the program. It is usually readonly.

sym hello_msg:
    data int.8 "Hello World!\0";

section .bss:  // The bss segment typically stores uninitialised data. It is read-write.

section .text:  // the text segment store the program's code. It is readable and executable.

entry {
    call [callconv] puts(hello_msg);
}

```


# Conditional compilation

The program's contents can be controlled with compile-time conditions. 

A compile time condition consists of a compile-time variable followed by a comparison operator and a constant.

Currently supported compile-time variables are as follows:
- `%ARCH`: The current target architecture, as provided in the `-arch` command line argument
- `%BITS`: The size of a pointer in the current target architecture, in bits
- `%ASM`: The current assembler, as provided in the `-asm` command line argument
- `%ENV`: The current environment, as provided in the `-env` command line argument


The "constant", or the second operand of a compile-time condition must be a name, a string literal or an integer literal.

Conditional compilation is controlled through four different statements:
- the `if` statement
- the `elif` statement
- the `else` statement
- the `endif` statement


None of these statements can appear within a code block. 

The only comparison operators supported yet are `==` and `!=`.


Example:

```
if %ENV == win64

fn [callconv] write_console($msg: ptr) {
    call [callconv] WriteConsoleA(console, $msg);
}

elif %ENV == posix

fn [callconv] write_console($msg: ptr) {
    call [callconv] fwrite(console, $msg);
}

else 

fn [callconv] write_console($msg: ptr) {
    // This sequence of instructions is just an example. It does not work on any real hardware.
    @x2 <- $msg;
    #int 0x1F;
}

endif

```










