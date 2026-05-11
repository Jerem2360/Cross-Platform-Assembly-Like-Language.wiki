Instructions inside code blocks can take 0 or more operands. This page presents the different types of operands available in the CroPALL language.


# Constants

These cannot be used as target operands, and represent values that are defined at compile time. 
Constants can be the following:
- integer literals, which match any `int.<x>` type
- floating point literals, which match any `float.<x>` type
- symbol names, which match the type `ptr`
- local label names, which can only be used as `goto`/`if ... goto` targets


[coming soon] Numeric literals (both int and float) can be expressed in binary (prefix `0b`), octal (prefix `0o`), decimal (no prefix), or hexadecimal (prefix `0x`).


# Storage locations

These can be used as target operands, and may be of the following types:
- box, with the `$` prefix
- named register, with the `@` prefix
- memory dereference (see below)

# Memory dereferences

Memory defererences can take two forms: either simple dereference or extended dereference.

## Simple Dereference

Simple dereferences have the form `pointer[type]`, where `pointer` can be any non memory non float operand (that is, int & ptr constants as well as non-float boxes and registers, and symbols) that matches the size of the type `ptr`, and `type` tells the compiler how to interpret the data pointed-to by the pointer.

Example:
```
    $x <- $y[int.32];
```

## Extended Dereference

Extended dereferences have the form `(pointer + index*scale)[type]` where `pointer` and `type` are the same as for simple dereferences. `index` can be any pointer-like operand except for memory and symbol operands. `scale` is an optional constant integer that must be a power of 2 between 1 and 8 and defaults to 1. 

Example:
```
    $x <- (label + $y * 4)[int.32];
```

