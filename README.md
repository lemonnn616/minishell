# README.md — Minishell (42/Codam)

A minimal shell implementation in C featuring parsing, environment handling, redirections, heredoc, pipelines, and a set of built-in commands.

## Features

- Interactive mode using `readline` (history + line editing)
- Non-interactive mode: `./minishell -c "command"`
- Tokenization with support for:
  - whitespace separation (spaces + other whitespace characters)
  - quotes `'...'` and `"..."` (quotes affect word boundaries)
  - backslash escaping `\` (context-dependent)
  - operators: `|`, `<`, `>`, `>>`, `<<`
- Expansion:
  - environment variables `$VAR`
  - last exit status `$?`
  - no expansion inside single quotes
- Redirections:
  - input: `< file`
  - output: `> file`
  - append: `>> file`
  - heredoc: `<< DELIM`
- Pipelines: `cmd1 | cmd2 | cmd3`
- Builtins:
  - `cd`, `echo`, `pwd`, `env`, `export`, `unset`, `exit`
- Environment stored as a linked list (`t_env`)
- Signal handling:
  - `Ctrl-C` in interactive mode resets the prompt line
  - `Ctrl-C` during heredoc / multiline quote completion forces EOF

## Dependencies

- C compiler (`cc`, `clang`, or `gcc`)
- `make`
- `readline` development package (headers + library)

On Ubuntu/Debian:
- `libreadline-dev`

## Build

1) Build:
- `make`

2) Clean / full clean / rebuild:
- `make clean`
- `make fclean`
- `make re`

## Run

Interactive:
- `./minishell`

Non-interactive:
- `./minishell -c "echo hello"`

## Examples

- `echo "hi" | wc -c`
- `cat < infile > outfile`
- `echo test >> logfile`
- `cat << EOF`
- `hello $USER`
- `EOF`

## Project Layout

includes/
  minishell.h
  libft/

sources/
  minishell.c           # main loop, prompt, -c mode
  signal.c              # signal setup/handlers
  tokenize/             # tokenizing user input
  parse/                # building command structures
  expand/               # variables, quotes, backslashes
  execute/              # execution, pipes, redirections, heredoc
  memory/               # linked-list helpers + free/cleanup

## Core Data Structures

### t_shell
- exit_status — current shell exit status
- env_list — environment list (t_env)

### t_env (singly linked list)
- name, value

### t_command (pipeline list)
- command — command name/path
- options — options string
- pattern — arguments string
- redirect — redirection list (t_redirect)
- next — next command in pipeline
- env_list — pointer to environment list

### t_redirect
- type — TEXTFILE, APPEND, HERE_DOC, PIPE, etc.
- is_input — input/output flag
- arg — filename / delimiter / content (depending on type)

### t_token
- token — raw token string
- type — E_COMMAND, E_OPTION, E_ARGUMENT, E_REDIRECTION, E_PIPE, E_FILENAME

## High-Level Execution Flow

- readline() reads a line (interactive) or takes -c input (non-interactive)
- parse_input():
  - checks for unclosed quotes; if needed, reads additional lines
  - tokenize() → token list
  - get_commands() → t_command pipeline list
- execute_commands() selects:
  - pipeline execution, or
  - single-command execution
- Updates exit_status

## Notes / Non-Goals

This project targets core minishell behavior. It does not claim full bash compatibility.

Commonly out of scope (unless implemented separately):
- &&, ||, ;, subshell (...)
- globbing *
- full job control (fg/bg)
- every bash corner-case of quoting/escaping

## Authors

- nmattos-
- iriadyns

---

# docs/ARCHITECTURE.md — Parsing & Execution Internals

This document explains how the shell transforms user input into command structures and executes them.

## 1) Input (Interactive / Non-Interactive)

### Interactive (sources/minishell.c)
- read_input() builds the prompt using $USER and current directory (getcwd)
- readline(prompt) reads a line
- non-empty lines are added to history

### Non-Interactive (./minishell -c "...")
- when -c is provided, argv[2] is parsed and executed once, then the process exits

## 2) Parsing: Quote Completion + Tokenization

### Unclosed quote detection (parse/parse.c)
- check_open_quotes() scans the input and detects whether ' or " remains open
- if a quote is open, read_till_quotes() reads extra lines (prompt "\ ") until the delimiter appears

### Tokenization (tokenize/*.c)
- input is split into tokens while respecting:
  - whitespace
  - operators: |, <, >, <<, >>
  - quoted segments
  - escape status (backslashes influence delimiter recognition)
- token types are assigned in give_token_types():
  - redirections, pipes, filenames, commands, options, arguments

## 3) Building the Command List (parse/get_commands.c, parse/assign.c)

- get_commands(tokens) produces a t_command linked list (pipeline), separated by |
- assign_token() fills:
  - command, options, pattern
  - and builds t_redirect list for <, >, >>, <<

## 4) Heredoc

### Read at parse time (parse/heredoc.c)
- for << DELIM, heredoc lines are read via readline("> ") until delimiter matches
- content is stored in cmd->pattern

### Prepare/restore around execution (execute/execution_without_pipe_3.c)
- prepare_heredoc() temporarily clears cmd->pattern so it is not treated as a normal argument
- restore_heredoc() moves the saved content into the heredoc redirection node

### Use at runtime (pipe and no-pipe execution)
- heredoc content is written into a temporary file (create_heredoc_file())
- the file is dup2’d into STDIN
- the temp file is unlinked after opening

## 5) Expansion / Argument Preparation (expand/*.c)

Main entry: prepare_arg(env_list, &str, shell):
1) variable expansion ($VAR, $?)
2) backslash processing
3) quote removal

Used by:
- argument building for execve (split + prepare)
- builtins that require expanded arguments (e.g., cd, export)

## 6) PATH Resolution (execute/find_path*.c)
- if the command contains /, it is validated as executable (and checked for “is a directory”)
- otherwise, PATH is split and searched for an executable match

## 7) Special Split Helper (execute/special_split*.c)
- double spaces may be temporarily marked and later restored to preserve splitting semantics
- used in quote-related splitting paths

## 8) Execution (Single vs Pipeline)

### Branch selection
execute_commands() checks whether a pipeline exists:
- pipeline → execution_with_pipe()
- single → execution_without_pipe()

### No pipe
- builtins run in the parent (with STDIN/STDOUT backup + restore for redirections)
- external commands fork → apply redirections/heredoc → execve

### With pipes
- per command: pipe() (if needed), fork()
- child sets up input/output via dup2, applies redirections/heredoc
- builtins execute in child and exit(code)
- parent closes unused fds and passes read-end forward
- waits for children at the end

## 9) Signals (signal.c)
- interactive SIGINT (Ctrl-C): resets the readline line and redisplays the prompt
- heredoc/multiline quote completion: SIGINT redirects stdin to /dev/null to force EOF
