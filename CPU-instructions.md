A code block is composed of a sequence of declarations, followed by a sequence of instructions and labels.

It also contains a set of boxes. 
A box is written `$<box_name>`. 
Boxes can either be parameters of the current code block, or defined through a declaration.
Boxes contain garbage data until they are first assigned a value.

Internally, each box is assigned a register on the CPU.

Code blocks that specify a return type can use the `result` keyword to refer to their return location.

# Declarations

Declarations define a box, and assigns it a type.
Using a box requires it to either be in the block's parameter list or to be declared in this way.

Example:
```
    $my_box: int.32;
```

# Instructions

Following the declarations, one can write a sequence of instructions, each accepting 0 or more [operands](https://github.com/Jerem2360/Cross-Platform-Assembly-Like-Language/wiki/Instruction-operands). Multiple types of instructions exist.

## "Simple" instructions

This type of instruction has the form:
```
<left operand> <operator> <right operand>;
```

Some instructions don't have a right operand.

There are several possible operators:
- `+=`: Adds the left operand and the right operand, and puts the result in the left operand. If one operand is a float, the other must also be. 
- `-=`: Subtracts the right operand from the left operand, and puts the result in the left operand. If one operand is a float, the other must also be. 
- `*=`: Multiplies the left operand and the right operand, and puts the result in the left operand. If one operand is a float, the other must also be. 
- `/=`: Divides the left operand by the right operand, and puts the quotient in the left operand. The remainder is discarded. If one operand is a float, the other must also be. 
- `<-`: Copies the right operand into the left operand. The size of the operation is that of the smallest operand. Never performs any conversion: the bits are copied as-is.
- `++`: Increments the left operand by 1. There is no right operand. The left operand cannot be a float.
- `--`: Decrements the left operand by 1. There is no right operand. The left operand cannot be a float. 
- `^=`: Performs a XOR between the bits of the left and right operands, and puts the result in the left operand. The operands cannot be floats.
- `&=`: Performs an AND between the bits of the left and right operands, and puts the result in the left operand. The operands cannot be floats.
- `|=`: Performs an OR between the bits of the left and right operands, and puts the result in the left operand. The operands cannot be floats.
- `%=`: Divides the left operand by the right operand, and puts the remainder in the left operand. The quotient is discarded. The operands cannot be floats.


## The goto instruction

The goto instruction jumps to the provided local label or address. The jump target is restricted to data of type `ptr`.

Example:
```
    goto mylabel;
```

## The if goto instruction

This instruction jumps to the provided local label if the given comparison is true.
The comparison can be:
- `<left> < <right>`
- `<left> > <right>`
- `<left> <= <right>`
- `<left> >= <right>`
- `<left> == <right>`
- `<left> != <right>`

The left and right operands can be boxes, registers, symbols or constants.


Example:
```
    if $var >= 10 goto my_label;
```


## The call instruction

Calls the provided symbol or function. If a calling convention is provided in the [attributes](https://github.com/Jerem2360/Cross-Platform-Assembly-Like-Language/wiki/Attributes), that calling convention is applied to the call. 
If the callee is known to have declared a calling convention, then this calling convention is used by default. So far, this is only detected if the callee is defined in the same source file as the call. 
Parameters and a return location can only be specified if a calling convention is defined.

Parameters, attributes and return location are optional.

Not specifying a return location for calling a function that has a return type simply discards the return value.

The target of call instructions is restricted to symbols or data of type `ptr`.

Example:
```
$out: int.32;
call [callconv] puts(message) -> $out;
```

This instruction always preserves the values of the local boxes by pushing them to the stack.
Specifying a calling convention changes the way those boxes are preserved.
However, it does not guarantee the preservation of any specific general purpose or floating point register.

The callee must be a pointer-like value, but cannot be a local label. 

## The exit instruction

This instruction exits the program with the provided exit code. The exit code is optional and defaults to 0.

Examples:
```
    exit 1;  // exits with code 1
```

```
    exit;  // exits with code 0
```

In bare-metal environments, this instruction halts the program and the exit code is ignored. (bare-metal is not supported yet though)

## Labels

Labels define named locations to which the current code block can jump with the `goto`/`if ... goto` instructions.

Example:

```
fn print_opt($msg: ptr) {
    if $msg == 0 goto end;
    call [callconv] puts(msg);
end:
}
```


## The return instruction

This instruction returns control to the caller. When control reaches the end of a code block, control is automatically returned to the caller, even if there is no explicit return instruction.

Example:
```
    return;
```

## Custom Instructions

The program can use CPU-specific instructions by prefixing their name with `#`. Note however that conditional compilation must be used in combination with this to preserve cross-platform-ness of the program.

Examples:
```
    #int 0x1F;   // call interrupt 0x1F
```

```
    #syscall;   // perform a syscall
```

Box operands of such instructions are substitued with the underlying register. 
There is no guarantee that a custom instruction will preserve registers or local boxes.
Custom instructions may break even a well-formed program if misused.



## Final example

```
fn {
    $i: int.32;
    $total: int.32;

    $total <- 0;
    $i <- 0;
    
loop:
    if $i >= 10 goto end;
    $total += $i;
    $i++;
    goto loop;

end:
    // now $total contains the sum of all numbers between 0 and 10
}
```


