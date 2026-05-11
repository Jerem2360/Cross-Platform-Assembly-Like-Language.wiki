A string literal is a sequence of characters enclosed in double quotes `"`.
It can contain any printable ascii characters other than `"`, which would mark the end of the string, or `\`, which is used for escape sequences. Other ascii characters can be expressed using escape sequences.

## Standard escape sequences

| Escape sequence | ASCII code | Character name  |
| --------------- | ---------- | --------------- |
| `\a`            | 0x07       | ALERT           |
| `\b`            | 0x08       | BACKSPACE       |
| `\t`            | 0x09       | HORIZONTAL_TAB  |
| `\n`            | 0x0a       | LINE_FEED       |
| `\v`            | 0x0b       | VERTICAL_TAB    |
| `\f`            | 0x0c       | FORM_FEED       |
| `\r`            | 0x0d       | CARRIAGE_RETURN |
| `\"`            | 0x22       | DOUBLE_QUOTE    |
| `\'`            | 0x27       | SINGLE_QUOTE    |
| `\\`            | 0x5c       | BACKSLASH       |
| ``\` ``         | 0x60       | BACKTICK        |

## Numeric escape sequences

Numeric escape sequences can represent any ascii character through its ascii numeric code.

The `\B` escape sequence is followed by 1 to 7 binary digits.
The `\o` escape sequence is followed by 1 to 3 octal digits.
The `\...` escape sequence, where `...` denotes 1 to 3 decimal digits.
The `\x` escape sequence is followed by 1 or 2 hexadecimal digits.

Examples:

```
data int.8 "\B0000100";  // represents the character with ascii code 4 (END_OF_TRANSMISSION)
data int.8 "\o020";  // represents the character with ascii code 16 (DATA_LINK_ESCAPE)
data int.8 "\097";   // represents the character with ascii code 97 (letter 'a')
data int.8 "\x7b";  // represents the character with ascii code 123 (symbol '{')
```

Hexadecimal digits are case-insensitive, but for bin, oct and hex, the first letter after the `\` must follow the case specified here.

