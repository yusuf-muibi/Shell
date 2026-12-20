# Simple Shell

A UNIX command line interpreter written in C as part of the ALX Software Engineering programme, in a pair with Oluwadamilola Owolabi. It follows the behaviour of `sh` for the features below.

## Features

+ Interactive and non interactive modes
+ Running programs found through the `PATH`
+ Built in commands for exiting the shell and working with the environment
+ Command history, variable handling and a custom line reader
+ Error messages in the same style as `sh`

## Source layout

| File | Purpose |
|:-|:-|
| `main.c`, `shell_loop.c` | Entry point and the read, parse, execute loop |
| `get_line.c`, `shell_tokenizer.c`, `cmd_parser.c` | Reading input and splitting it into commands |
| `shell_builtin.c`, `shell_builtin1.c` | Built in commands |
| `shell_environ.c`, `get_environment.c` | Environment handling |
| `shell_vars.c`, `cmd_history.c` | Variables and history |
| `shell_lists.c`, `shell_lists_contd.c`, `shell_memory.c`, `reallocate.c` | Linked lists and memory helpers |
| `shell_string.c`, `shell_string_contd.c`, `_atoi.c` | String helpers |
| `error_shell.c`, `error_shell_contd.c`, `exit_shell.c` | Errors and exit handling |
| `shell.h` | Prototypes and shared types |
| `simpleshell_man` | Manual page |

## Build and run

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 *.c -o hsh
./hsh
```

## Authors

See `AUTHORS`.
