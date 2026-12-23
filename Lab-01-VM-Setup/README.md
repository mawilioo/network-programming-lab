# Lab 1: VM Setup, Introduction to C, GitHub & Linux

## Overview

This repository contains the source code and documentation for **Lab 1**, covering Ubuntu Linux virtual machine setup, remote SSH access, Git/GitHub basics, compiling C programs with `gcc`, and checking open ports and running processes in Linux.

## Prerequisites

- **Hypervisor:** Oracle VirtualBox or VMware Workstation Player
- **OS:** Ubuntu Server (18.04.3 LTS or later)
- **Tools:** `gcc`, `git`, `openssh-server`, `net-tools` (for `ifconfig` and `netstat`), PuTTY (Windows SSH client)

```bash
sudo apt update && sudo apt install -y build-essential git openssh-server net-tools
```

## Files

| File           | Description                                                            |
| :------------- | :--------------------------------------------------------------------- |
| `helloworld.c` | Basic C program printing a greeting message                            |
| `userinput.c`  | C program reading an integer (`age`) from user input and displaying it |

## How to Compile and Run

### 1. Hello World

```bash
gcc -o helloworld.out helloworld.c
./helloworld.out
```

**Output:**

![alt text](image.png)

### 2. User Input

```bash
gcc -o userinput.out userinput.c
./userinput.out
```

**Output:**

![alt text](image-1.png)

## Useful Linux Commands Practiced

- `uname -a` — Display Linux kernel and system information
- `ifconfig` — Display network interface IP addresses
- `ls -l` — List files with detailed permissions and sizes
- `netstat -an | grep :<port>` — Check if a specific port is open/active
- `ps waux | grep <command>` — Check if a program/process is currently running

## Key Takeaways

- Configured an Ubuntu Server VM with NAT networking and connected remotely over SSH.
- Learned to create, edit, and compile C programs from the Linux terminal using `nano` and `gcc`.
- Used Git and GitHub to track lab code and push changes to a remote repository.
