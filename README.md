# Mini-Shell-Implementation
Mini Shell Implementation is a command-line shell developed using C programming that simulates basic Linux shell functionality. It supports command execution, process creation using fork(), program execution using exec(), and process management using wait(). This project demonstrates Linux system calls and process handling.

## 📌 Project Overview

The **Mini Shell Implementation in C** is a Linux-based system programming project that demonstrates the working of a basic command-line shell. It provides an interactive environment where users can enter and execute Linux commands, similar to the standard Linux terminal.

The shell uses Linux system calls to create and manage processes, execute commands, handle files, and support communication between processes.

## 🎯 Objective

The main objective of this project is to understand Linux system programming concepts, including process creation, process execution, inter-process communication, file descriptors, input/output redirection, and signal handling.

## ✨ Key Features

- **Command Execution:** Executes Linux commands using `fork()` and `execvp()`.
- **Process Management:** Creates and manages child processes using `fork()` and `waitpid()`.
- **Built-in Commands:** Supports commands such as `cd`, `pwd`, `help`, and `exit`.
- **Input/Output Redirection:** Supports `<`, `>` and `>>` operators.
- **Pipelines:** Executes multiple commands using the pipe (`|`) operator.
- **Background Execution:** Runs commands in the background using `&`.
- **Signal Handling:** Handles signals such as `SIGINT` and `SIGCHLD`.
- **Command Parsing:** Reads user input and separates commands into arguments.

## 🛠️ Technologies Used

- Programming Language: C
- Operating System: Linux
- Compiler: GCC
- Build Tool: Make
- Version Control: Git and GitHub

### Linux System Calls and Functions

- `fork()` – Creates a child process.
- `execvp()` – Executes Linux commands.
- `waitpid()` – Waits for child processes.
- `getpid()` – Gets the current process ID.
- `getppid()` – Gets the parent process ID.
- `pipe()` – Creates communication between processes.
- `dup2()` – Redirects file descriptors.
- `chdir()` – Changes the current working directory.
- `open()` – Opens files.
- `close()` – Closes file descriptors.
- `sigaction()` – Handles signals.

## 📂 Project Structure

```text
mini_shell/
│
├── src/
│   ├── main.c
│   ├── parser.c
│   ├── execute.c
│   ├── builtin.c
│   ├── redirect.c
│   ├── pipeline.c
│   ├── jobs.c
│   └── signals.c
│
├── include/
│   └── minishell.h
│
├── tests/
│   └── test_commands.sh
│
├── Makefile
└── README.md
```

## 📁 Files Used

| File Name | Description |
|---|---|
| `main.c` | Main function, shell prompt, and input loop |
| `parser.c` | Parses user input and separates commands and arguments |
| `execute.c` | Executes external Linux commands |
| `builtin.c` | Implements built-in commands such as `cd`, `pwd`, `help`, and `exit` |
| `redirect.c` | Handles input and output redirection |
| `pipeline.c` | Implements command piping |
| `jobs.c` | Placeholder for future job-control functionality |
| `signals.c` | Handles signals and child process cleanup |
| `minishell.h` | Contains function declarations and required definitions |
| `Makefile` | Compiles and builds the project |
| `test_commands.sh` | Contains test commands |
| `README.md` | Project documentation |

## 📚 Important Header Files

- `stdio.h` – Input and output operations.
- `stdlib.h` – Memory allocation and utility functions.
- `string.h` – String handling functions.
- `unistd.h` – Linux system calls.
- `sys/wait.h` – Process synchronization.
- `fcntl.h` – File operations and redirection.
- `signal.h` – Signal handling.
- `sys/types.h` – Process-related data types.

## ⚙️ Compilation and Execution

**Step 1: Clone the repository**

```bash
git clone <repository-url>
```

**Step 2: Navigate to the project directory**

```bash
cd mini_shell
```

**Step 3: Compile the project**

```bash
make
```

**Step 4: Run the Mini Shell**

```bash
./minishell
```

**Step 5: Exit the shell**

```bash
exit
```

## 🧪 Sample Commands

```bash
pwd
ls -l
echo Hello Linux
cd /tmp
ls | grep txt
echo Hello > output.txt
cat < output.txt
sleep 10 &
exit
```

## 🎓 Learning Outcomes

- Understanding Linux process creation and execution.
- Working with system calls in C.
- Implementing command parsing and execution.
- Understanding pipes and file redirection.
- Managing foreground and background processes.
- Learning file descriptor operations.
- Handling Linux signals and child processes.

## 🚀 Future Enhancements

- Implement advanced job control with `jobs`, `fg`, and `bg`.
- Support environment variables.
- Implement command history.
- Add command auto-completion.
- Support advanced shell features.

## Conclusion
This project provides practical experience in developing a basic command-line shell and understanding the internal working of Linux process management and command execution.

## Developed by : 
Ravulakollu shirisha

Project :  Mini Shell Implementation 
