<div align="center">

# 🐚 minishell

**A bash-like Unix shell written from scratch in C**

![C](https://img.shields.io/badge/C-4F86B0?style=flat-square&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-7BAFD4?style=flat-square&logo=linux&logoColor=white)
![GNU Readline](https://img.shields.io/badge/GNU%20Readline-7BAFD4?style=flat-square)
![42 Madrid](https://img.shields.io/badge/42-Madrid-4F86B0?style=flat-square)

<img src="assets/demo.svg" alt="Animated minishell session: variables, pipes, heredoc, errors and exit status" width="760" />

[✨ Features](#-features) · [🚀 Getting started](#-getting-started) · [🧠 How it works](#-how-it-works) · [🗂️ Project structure](#️-project-structure) · [📚 What I learned](#-what-i-learned)

</div>

---

## ✨ Features

Click on any feature to see an example 👇

<details>
<summary><b>🔗 Pipes</b> — chain commands with <code>|</code></summary>
<br/>

The output of each command becomes the input of the next one.

```bash
echo "one two three" | tr ' ' '\n' | sort -r
```
</details>

<details>
<summary><b>📂 Redirections</b> — <code>&lt;</code> <code>&gt;</code> <code>&gt;&gt;</code></summary>
<br/>

| Operator | Meaning | Example |
|---|---|---|
| `<` | read input from a file | `wc -l < notes.txt` |
| `>` | write output to a file (overwrite) | `ls > files.txt` |
| `>>` | write output to a file (append) | `echo done >> log.txt` |
</details>

<details>
<summary><b>📝 Heredoc</b> — <code>&lt;&lt;</code> multi-line input</summary>
<br/>

Reads lines until the delimiter. Variables are expanded, unless the delimiter is quoted.

```bash
cat << EOF
Hello $USER
EOF
```
</details>

<details>
<summary><b>💲 Variables and exit status</b> — <code>$VAR</code> and <code>$?</code></summary>
<br/>

```bash
export NAME=world
echo "Hello, $NAME"   # Hello, world
echo '$NAME'          # $NAME  (single quotes are not expanded)
unknown_cmd
echo $?               # 127
```
</details>

<details>
<summary><b>⌨️ Signals</b> — behaves like bash</summary>
<br/>

| Keys | Effect |
|---|---|
| `Ctrl-C` | cancels the current line and shows a new prompt |
| `Ctrl-D` | exits the shell |
| `Ctrl-\` | does nothing |
</details>

<details>
<summary><b>🧰 Built-in commands</b> — run inside the shell process</summary>
<br/>

| Command | What it does |
|---|---|
| `echo [-n]` | prints its arguments |
| `cd <dir>` | changes the current directory |
| `pwd` | prints the current directory |
| `export NAME=value` | sets an environment variable |
| `unset NAME` | removes an environment variable |
| `env` | lists the environment |
| `exit [code]` | exits the shell |

Any other command is searched for in the `PATH` and run in a child process.
</details>

<details>
<summary><b>🕘 History</b> — use ↑ and ↓ to reuse commands</summary>
<br/>

Every non-empty line is saved with GNU Readline.
</details>

---

## 🚀 Getting started

**Requirements:** Linux, `cc`, `make` and GNU Readline.

```bash
# Debian / Ubuntu
sudo apt install build-essential libreadline-dev

git clone https://github.com/manuelcuesta2005/minishell.git
cd minishell
make
./minishell
```

| Make rule | What it does |
|---|---|
| `make` | builds `libft` and `minishell` |
| `make clean` | removes the object files |
| `make fclean` | removes the object files and the binary |
| `make re` | rebuilds everything |

---

## 🧠 How it works

Every line you type goes through four stages. The animation follows one real example, from the keyboard to the file it writes:

<div align="center">
<img src="assets/pipeline.svg" alt="Animated diagram: the line cat < in.txt | grep 42 > out.txt goes through input, lexer, parser, executor and the result written to out.txt" width="880" />
</div>

1. **Input** – `readline()` reads the line and saves it in the history.
2. **Lexer** – splits the line into typed tokens (command, argument, pipe, redirection), respecting quotes, and expands `$VAR` and `$?`.
3. **Parser** – groups the tokens into a linked list of commands, each one with its arguments and input/output files, and prepares the heredocs.
4. **Executor** – runs built-ins in the shell itself. For other commands it creates one child process each with `fork()`, connects them with `pipe()` and `dup2()`, runs them with `execve()` and saves the exit status in `$?`.
5. **Result** – in the example, `grep` keeps only the lines with `42`, so `out.txt` ends up with `42 Madrid` and `minishell 42`.

---

## 🗂️ Project structure

```text
minishell/
├── include/          # headers and data structures (tokens, commands, env)
├── libft/            # my own C standard library
└── src/
    ├── minishell.c   # main loop: read → lex → parse → execute → free
    ├── tokenizer/    # lexer, quotes and variable expansion
    ├── parser/       # command list and heredoc
    ├── exec/         # fork, pipes, redirections and signals
    ├── built-ins/    # echo, cd, pwd, export, unset, env, exit
    └── program/      # start-up and memory cleanup
```

---

## 📚 What I learned

- 🧬 **Processes:** `fork`, `execve`, `waitpid` and exit codes.
- 🔌 **File descriptors and pipes:** connecting processes with `pipe` and `dup2`.
- 📡 **Signals:** handling `SIGINT` and `SIGQUIT` in an interactive program.
- 🧩 **Lexing and parsing:** turning a line of text into a structure that can be run, by hand.
- 🧹 **Memory:** a long-running program that frees everything after each command.

---

## 👥 Authors

<div align="center">

Made at **42 Madrid** by:

<a href="https://github.com/manuelcuesta2005"><img src="assets/author-manuelcuesta2005.svg" alt="Manuel Cuesta (@manuelcuesta2005)" width="400" /></a>
<a href="https://github.com/nrosm"><img src="assets/author-nrosm.svg" alt="nroson-m (@nrosm)" width="400" /></a>

</div>
