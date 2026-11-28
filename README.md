# ALX System Engineering and DevOps: Shell

My first Bash projects from the ALX Software Engineering programme. Each task is
a short, executable Bash script that solves one problem on the command line,
building up from navigating the file system to text processing and arithmetic.

## Projects

| # | Project | Topics |
|---|---|---|
| 0x00 | [Shell basics](0x00-shell_basics) | Navigating the file system, listing, copying, moving and deleting files, symbolic links, wildcards, and a custom `file` magic database (`school.mgc`) |
| 0x01 | [Shell permissions](0x01-shell_permissions) | Users and groups, `chmod` in octal and symbolic form, `chown`, `chgrp`, and permissions on symbolic links |
| 0x02 | [Shell, I/O redirections and filters](0x02-shell_redirections) | `>`, `>>`, `<` and pipes, `head`, `tail`, `find`, `sort`, `uniq`, `grep`, `tr`, `rev`, `cut` and `wc` |
| 0x03 | [Shell, init files, variables and expansions](0x03-shell_variables_expansions) | Aliases, local and global variables, `PATH`, arithmetic expansion, number base conversion, and `printf` formatting |

## Example tasks

| Script | What it does |
|---|---|
| `0x00-shell_basics/102-tree` | Creates a nested directory tree in one command |
| `0x02-shell_redirections/13-unique` | Prints only the lines that appear exactly once in its input |
| `0x02-shell_redirections/22-users_and_homes` | Lists each user and their home directory from `/etc/passwd`, sorted |
| `0x03-shell_variables_expansions/11-binary_to_decimal` | Converts a binary number in a variable to decimal |
| `0x03-shell_variables_expansions/101-rot13` | ROT13-encodes text with `tr` |

## Running a script

Every script starts with `#!/bin/bash` and is executable.

```bash
git clone https://github.com/Qwamzz/alx-system_engineering-devops1.git
cd alx-system_engineering-devops1/0x00-shell_basics
./0-current_working_directory
```

## Environment

- Ubuntu 20.04 LTS
- GNU Bash
