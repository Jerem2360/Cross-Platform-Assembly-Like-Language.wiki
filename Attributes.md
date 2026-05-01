Attributes are a special syntax that give additional properties to certain objects and instructions.
They consist of a list of names in square brackets separated by commas:
```
[attr0, attr1, attr2]
```

Currently, the only supported attribute is the calling convention.
It can be applied to a code block or a call instruction, and tells the compiler what convention to use when a call is performed.

Using the name `callconv` selects the default calling convention for the current platform, and naming a specific calling convention selects that specific calling convention.

Examples:
```
[callconv]   // selects the default calling convention
```

```
[win_x64]  // windows calling convention for x86-64, fails if that callconv is unavailable
```

```
[systemv_x64]  // SystemV calling convention for x86-64, fails if that callconv is unavailable
```