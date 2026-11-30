*This project has been created as part of the 42 curriculum by mural.*

# get_next_line

## Description

`get_next_line` is a function that reads a file descriptor **one line at a
time**:

```c
char	*get_next_line(int fd);
```

The system call `read()` does not know what a line is: it only returns a number
of bytes (at most `BUFFER_SIZE`). One call can return half a line, or one line
plus the beginning of the next one. `get_next_line` hides this problem: every
call returns exactly one line, including its terminating `\n` (the last line of
a file has no `\n` if the file does not end with one).

- It returns the line that was read, allocated with `malloc` (the caller must
  `free` it).
- It returns `NULL` when there is nothing left to read or when an error occurs.
- It works with regular files and with the standard input (`fd` 0).

The main goal of the project is to learn how **static variables** work in C: the
function has to remember the bytes that were read but not returned yet, between
two calls, without using a global variable.

## Instructions

### Files

| File                    | Content                                           |
|-------------------------|---------------------------------------------------|
| `get_next_line.h`       | Prototypes, includes, default `BUFFER_SIZE`       |
| `get_next_line.c`       | `get_next_line` and its static helper functions   |
| `get_next_line_utils.c` | `ft_strlen`, `ft_strchr`, `ft_strjoin`, `ft_substr` |

### Compilation

There is no Makefile: the function is compiled together with a program that
uses it. The buffer size is chosen at compile time with `-D BUFFER_SIZE=n`. If
the flag is not given, the default value `42` from the header is used.

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

### Usage example

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("test.txt", O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

To read from the standard input, call `get_next_line(0)`.

## Algorithm

### The idea: a static "stash"

The function uses **one static variable**, `stash`. It contains the bytes that
were read from the file but not returned to the caller yet. Because it is
`static`, its value is kept between two calls of `get_next_line`.

Each call has three steps:

1. **Read into the stash (`ft_read_to_stash`)**
   While the stash does not contain a `\n` and `read` still returns data, read
   `BUFFER_SIZE` bytes into a buffer, put a `\0` at the end, and add the buffer
   to the end of the stash with `ft_strjoin` (which frees the old stash).
   The loop stops as soon as a `\n` is found, or at the end of the file.

2. **Extract the line (`ft_get_line`)**
   Count the characters of the stash up to the first `\n` (included), and copy
   them into a new string with `ft_substr`. This is the line returned to the
   caller.

3. **Keep the rest (`ft_new_stash`)**
   The characters after the `\n` become the new stash. If nothing is left, the
   stash is freed and set to `NULL`, so no memory stays allocated at the end of
   the file.

Example with `BUFFER_SIZE = 10` and the file `"Merhaba\n42 Istanbul\n"`:

| Call | `read` returns   | Stash before extraction  | Returned line    | New stash      |
|------|------------------|--------------------------|------------------|----------------|
| 1    | `"Merhaba\n42"`  | `"Merhaba\n42"`          | `"Merhaba\n"`    | `"42"`         |
| 2    | `" Istanbul\n"`  | `"42 Istanbul\n"`        | `"42 Istanbul\n"`| `NULL`         |
| 3    | `0` (EOF)        | `NULL`                   | `NULL`           | `NULL`         |

### Why this algorithm?

- **It reads as little as possible.** Reading stops as soon as a full line is
  in the stash, as the subject asks. The whole file is never loaded into memory,
  so it also works with the standard input and with very large files.
- **It works with any `BUFFER_SIZE`.** With `BUFFER_SIZE = 1` the loop simply
  runs once per byte; with a huge value a single `read` can bring many lines,
  and the extra lines wait in the stash for the next calls.
- **The buffer is allocated with `malloc`, not on the stack.** A buffer like
  `char buffer[BUFFER_SIZE]` with `BUFFER_SIZE = 10000000` would need 10 MB of
  stack, more than the usual stack limit (8 MB on Linux), and the program would
  crash. On the heap this size is not a problem. The buffer is freed before
  `get_next_line` returns.
- **It is simple to follow.** Each step is a small function with one job, and
  the only state is a single `char *`.

### Error handling and memory

- `fd < 0` or `BUFFER_SIZE <= 0` → `NULL` immediately.
- `read` returns `-1` → the stash is freed and `NULL` is returned.
- A `malloc` failure → everything allocated is freed and `NULL` is returned.
- When the end of the file is reached, the stash is already `NULL`, so a program
  that reads until `get_next_line` returns `NULL` has no memory leak.

### Undefined behaviour (as stated in the subject)

- Reading a binary file.
- Changing the file after a call, before `read` reaches the end of the file.

## Resources

- `man 2 read`, `man 2 open`, `man 3 malloc`
- [cppreference – Storage duration (static)](https://en.cppreference.com/w/c/language/storage_duration)
- [GNU C Library – Static variables](https://www.gnu.org/software/c-intro-and-ref/manual/html_node/Static-Local-Variables.html)
- [Valgrind quick start](https://valgrind.org/docs/manual/quick-start.html) – to check memory leaks

### Use of AI

AI was used for the following purposes:

- **Learning the topic:** to get explanations about static variables, the
  behaviour of `read()` and the edge cases of the project (`BUFFER_SIZE` values,
  end of file, standard input).
- **Writing this README.md:** to help prepare and structure the documentation.
