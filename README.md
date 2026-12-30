# Minishell

A small Unix shell written in C that follows the behavior of Bash. It reads a command line, parses it and runs the programs with `fork`, `execve` and `waitpid`.

## Features

- Runs programs from `PATH`, or from a relative or absolute path
- Pipelines of any length: `ls | grep src | wc -l`
- Redirections: `<`, `>`, `>>` and heredoc `<<`
- Single and double quotes
- Environment variables (`$HOME`) and last exit status (`$?`)
- Command history with the arrow keys
- Signals: `Ctrl+C` gives a new prompt, `Ctrl+D` exits, `Ctrl+\` does nothing at the prompt

**Built-in commands**

| Command | Effect |
| --- | --- |
| `echo` | Prints text, with the `-n` option |
| `cd` | Changes directory and updates `PWD` and `OLDPWD` |
| `pwd` | Prints the current directory |
| `export` | Sets environment variables |
| `unset` | Removes environment variables |
| `env` | Prints the environment |
| `exit` | Leaves the shell, with an optional exit status |

## Build and run

You need `make`, a C compiler and the readline library.

```bash
# Debian or Ubuntu
sudo apt install build-essential libreadline-dev

git clone https://github.com/Alibababs/minishell.git
cd minishell
make
./minishell
```

## Examples

```text
minishell> export NAME=42
minishell> echo "Hello $NAME" > out.txt
minishell> cat < out.txt | wc -c
9
minishell> ls /nope
ls: cannot access '/nope': No such file or directory
minishell> echo $?
2
```

## How it works

Each command line goes through four steps:

1. **Lexer** (`srcs/lexer`): splits the line into words, pipes and redirections, and rejects unclosed quotes.
2. **Expander** (`srcs/expander`): replaces the variables and `$?`, and removes the quotes.
3. **Parser** (`srcs/parsing`): checks the syntax.
4. **Execution** (`srcs/exec`): builds the list of commands, opens the pipes and files, then creates one child process per command. A built-in that is alone on the line runs in the shell itself, so that `cd` or `export` can change its state.

The project also uses my own C library, `libft`, included in the repository.

## Check the memory

`supp.supp` hides the memory that readline keeps for itself:

```bash
valgrind --leak-check=full --suppressions=supp.supp ./minishell
```

## Not supported

The project covers the mandatory part of the subject. It does not handle `;`, `&&`, `||`, parentheses or wildcards (`*`).
