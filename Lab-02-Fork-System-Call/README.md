# Lab 2: Fork System Call in C

## 1. Objective

To understand UNIX process creation using the `fork()` system call, differentiate between parent and child processes using PIDs and return values, synchronize execution with `wait()`, organize multi-process programs with functions and loops, and implement a custom 4-child interactive program.

---

## 2. Lab Activities & Findings

### 2.1 Basic `fork()` Example (`fork_basic.c`)

- **Output Count:** Printed `Hello World` **2 times**.
- **Explanation:** `fork()` duplicates the calling process into a parent process and a child process. Both processes continue executing from the statement immediately after `fork()`, so both invoke `printf("Hello World \n");`.
- **Actual Output:**

```text
Hello World
Hello World
```

_Screenshot:_

![fork basic output](screenshots/2-1-basic.png)

#### Commenting Out `#include <unistd.h>`

- **Observed Compiler Output:**

```text
fork_basic.c: In function ‘main’:
fork_basic.c:7:9: error: implicit declaration of function ‘fork’ [-Wimplicit-function-declaration]
    7 |         fork();
      |         ^~~~
```

- **Explanation:** `unistd.h` declares the `fork()` function prototype. Removing it causes GCC to report an implicit declaration warning (on older GCC versions, where it may still link and run) or a compilation error (on newer GCC versions that enforce C99/C11+ function prototypes strictly).

_Screenshot:_

![commented unistd output](screenshots/2-1-no-unistd.png)

---

### 2.2 Differentiating Parent and Child Processes

#### Without `wait()` (`fork_pid.c`)

- **Parent PID:** `38724`
- **Child PID:** `38725`
- **Actual Output:**

```text
I am the parent process: pid=38724, child pid=38725
I am the child process: pid=38725
```

- **Purpose of `perror()`:** Displays a descriptive error message to `stderr` consisting of the custom string argument (e.g., `"fork"`), a colon, and the system error message corresponding to the current `errno` value.

_Screenshot:_

![fork pid without wait](screenshots/2-2-pid.png)

#### With `wait(NULL)` (`fork_wait.c`)

- **Actual Output:**

```text
I am the child process: pid=38761
I am the parent process: pid=38760, child pid=38761
```

- **Difference & Explanation:** Without `wait(NULL)`, the parent and child execute concurrently and the output order depends on the OS scheduler (the parent often finishes/prints first). Adding `wait(NULL)` guarantees that the child process prints **before** the parent process because the parent pauses until the child terminates.
- **Purpose of `wait()`:** Suspends the parent process until one of its child processes terminates and reaps the child's exit status (preventing zombie processes). Passing `NULL` discards the child's exit status value.

_Screenshot:_

![fork pid with wait](screenshots/2-2-wait.png)

---

### 2.3 Functions and Looping in Multi-Process Programs

#### Using Functions (`fork_func.c`)

- **Output Count:** Printed **2 lines** (`Salam, saya anak tau` and `Dan saya adalah bapaknya`).
- **Actual Output:**

```text
Salam, saya anak tau
Dan saya adalah bapaknya
```

- **Why Functions Are Easier:** Separating child and parent logic into `childTask()` and `parentTask()` makes `main()` concise, improves readability and modularity, simplifies debugging, and avoids code duplication.
- **Fixes Applied to Lab Guide Code:** Corrected misplaced closing braces `}` around `childTask()`, `parentTask()`, `if`, and `else`; added missing `=` in `pid_t pid = fork();`; fixed missing backslash in `\n`.

_Screenshot:_

![fork functions output](screenshots/2-3-func.png)

#### Looping to Create Multiple Children (`fork_loop.c`)

- **Total Child Processes Created:** **12 child processes** (`i = 1` to `12`).
- **Explanation:** Because each child executes `exit(0)` immediately after printing its PPID and PID, children do not continue the loop or spawn grandchildren. Only the parent iterates all 12 times.
- **Fixes Applied to Lab Guide Code:** Added missing `=` in `pid_t pid = fork();` and moved the closing brace `}` after `exit(0);` so the `if`/`else` structure compiles cleanly.
- **Actual Output:**

```text
Parent process => PID=38848
Waiting for child processes to finish...
Child process => PPID=38848, PID=38849
child process finished.
Parent process => PID=38848
Waiting for child processes to finish...
Child process => PPID=38848, PID=38850
child process finished.
Parent process => PID=38848
Child process => PPID=38848, PID=38851
Waiting for child processes to finish...
child process finished.
Parent process => PID=38848
Child process => PPID=38848, PID=38852
Waiting for child processes to finish...
child process finished.
Parent process => PID=38848
Waiting for child processes to finish...
Child process => PPID=38848, PID=38853
child process finished.
Parent process => PID=38848
Child process => PPID=38848, PID=38854
Waiting for child processes to finish...
child process finished.
Parent process => PID=38848
Child process => PPID=38848, PID=38855
Waiting for child processes to finish...
child process finished.
Parent process => PID=38848
Child process => PPID=38848, PID=38856
Waiting for child processes to finish...
child process finished.
Parent process => PID=38848
Child process => PPID=38848, PID=38857
Waiting for child processes to finish...
child process finished.
Parent process => PID=38848
Child process => PPID=38848, PID=38858
Waiting for child processes to finish...
child process finished.
Parent process => PID=38848
Waiting for child processes to finish...
Child process => PPID=38848, PID=38859
child process finished.
Parent process => PID=38848
Waiting for child processes to finish...
Child process => PPID=38848, PID=38860
child process finished.
```

_Screenshot:_

![fork loop output](screenshots/2-3-loop.png)

---

### 2.4 Custom 4-Child Name Prompt Program (`fork_4children.c`)

- **Design:** Uses a `for` loop (`i = 1` to `4`) to spawn 4 child processes. Each child calls `childTask(i)` to prompt the user for a name and print it back, then exits. The parent calls `wait(NULL)` inside the loop so each child completes its terminal input cleanly without overlapping prompts, and finally prints `Job is done` after all 4 children have finished.
- **Actual Output:**

```text
[Child 1 | PID=38915] Enter your name: adam
[Child 1 | PID=38915] Hello, adam!

[Child 2 | PID=38916] Enter your name: muhaimin
[Child 2 | PID=38916] Hello, muhaimin!

[Child 3 | PID=38917] Enter your name: aqeel
[Child 3 | PID=38917] Hello, aqeel!

[Child 4 | PID=38918] Enter your name: hakimi
[Child 4 | PID=38918] Hello, hakimi!

Job is done
```

_Screenshot:_

![4-child program output](screenshots/2-4-custom.png)

---

## 3. Files in This Repository

| File               | Description                                                                     |
| :----------------- | :------------------------------------------------------------------------------ |
| `fork_basic.c`     | Basic `fork()` example printing twice                                           |
| `fork_pid.c`       | Identifies parent and child using `fork()` return value and `getpid()`          |
| `fork_wait.c`      | Adds `wait(NULL)` to synchronize parent after child                             |
| `fork_func.c`      | Multi-process program organized with `childTask()` and `parentTask()`           |
| `fork_loop.c`      | Loop spawning 12 sequential child processes                                     |
| `fork_4children.c` | Custom 4-child interactive name prompt using `fork`, `wait`, function, and loop |

---

## 4. Conclusion

This lab demonstrated how `fork()` duplicates processes in UNIX/Linux, how return values (`0`, positive PID, `-1`) separate child, parent, and error paths, why `wait()` is essential for deterministic synchronization and avoiding zombie processes, and how combining functions with loops keeps multi-process C programs clean and manageable.
