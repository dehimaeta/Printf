# Printf
Reimplementation of `printf` in C.

## Supported conversions
`%c %s %p %d %i %u %x %X %%`

## Build
    make   # builds libftprintf.a

## Usage
    ft_printf("Hello %s, you are %d\n", "Ray", 42);

## What I learned
Variadic functions (`va_list`), format parsing, number base conversion.
