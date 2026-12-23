# Lab 1: Virtual Machine Setup, Introduction to C Programming, GitHub & Linux

## 1. Objective

To set up an Ubuntu Linux virtual machine with internet and SSH access, install and configure Git with GitHub, write and compile basic C programs using `gcc`, and inspect open ports and running processes in Linux.

---

## 2. Lab Activities & Findings

### 2.1 Linux Virtual Machine Setup

- **Hypervisor & OS:** Installed VMware Workstation Player and deployed Ubuntu Server 26.04.1.
- **Network Connectivity:** Configured the VM network adapter as **NAT** and verified internet access by pinging public DNS servers (`ping 8.8.8.8` / `ping 1.1.1.1`).

#### `uname -a` Output & Explanation

```text
Linux mawilioo-ubuntu 7.0.0-42-generic #42-Ubuntu SMP PREEMPT_DYNAMIC Thu Oct 15 08:06:44 UTC 2026 x86_64 GNU/Linux
```

- **Explanation:**
  - **Kernel Name** (`Linux`) — Identifies the operating system kernel.
  - **Hostname** — The network name assigned to the Ubuntu VM.
  - **Kernel Release** — The specific version and build of the Linux kernel.
  - **Kernel Version** — Build number and the date/time the kernel was compiled.
  - **Architecture** (e.g., `x86_64`) — The CPU architecture of the system.
  - **Operating System** (`GNU/Linux`) — The OS environment.

_Screenshot:_

![uname -a output](screenshots/uname.png)

#### Remote Access via SSH (PuTTY)

- Installed and enabled `openssh-server` on the Ubuntu VM.
- Checked the VM's IP address using `ifconfig` (or `ip a`).
- Connected remotely from Windows using PuTTY over SSH (port `22`, or via VirtualBox NAT port forwarding).

_Screenshot:_

![SSH via PuTTY](screenshots/ssh-putty.png)

---

### 2.2 Version Control (Git & GitHub)

- Installed Git on Ubuntu Linux (`sudo apt install git`) and verified the installation with `git --version`.
- Created a GitHub account and set up a repository to store and track lab work.

_Screenshots:_

![Git installed](screenshots/git-install.png)

![GitHub profile](screenshots/github-profile.png)

---

### 2.3 Introduction to C and Linux

#### 1. Hello World Program (`helloworld.c`)

- Created `helloworld.c` using `nano`, saved (`Ctrl+O`, `Enter`), exited (`Ctrl+X`), and verified the file with `ls -l`.
- **Default compilation (`gcc helloworld.c`):** Produced an executable named `a.out`. Running `./a.out` printed:
  ```text
  Hello World!I Love C
  ```
- **Named compilation (`gcc -o helloworld.out helloworld.c`):** Produced `helloworld.out` instead of overwriting `a.out`. Running `./helloworld.out` produced the same output:
  ```text
  Hello World!I Love C
  ```
- **Finding:** Specifying `-o <filename>` prevents newly compiled programs from overwriting `a.out`.

_Screenshot:_

![helloworld output](screenshots/helloworld-out.png)

#### 2. User Input Program (`userinput.c`)

- Created and compiled `userinput.c` with `gcc -o userinput.out userinput.c`.
- **Output (`./userinput.out`):**
  ```text
  Hi, how old are you? > 67
  You are 67 years old
  ```

_Screenshot:_

![userinput output](screenshots/userinput-out.png)

#### 3. Checking Open Ports (`netstat`)

- Ran `netstat -an | grep :<port>` (e.g., `:80` or `:22`) to check active listening ports and connections.

```text
mawilioo@mawilioo-ubuntu:~$ netstat -an | grep :22 && netstat -an | grep :80
```

- **Finding:** Confirmed which network ports were open/listening on the VM.

_Screenshot:_

![netstat output](screenshots/netstat.png)

#### 4. Checking Running Programs (`ps`)

- Ran `ps waux | grep <command>` (e.g., `ssh`) to inspect active processes.

```text
mawilioo@mawilioo-ubuntu:~$ ps waux | grep ssh
```

- **Finding:** Verified how to locate running processes and check whether a service/program is still active.

_Screenshot:_

![ps output](screenshots/ps.png)

---

## 3. Conclusion

This lab provided hands-on experience setting up an Ubuntu Server VM with NAT networking and remote SSH access, using Git and GitHub for version control, creating and compiling C programs with `gcc` (`a.out` vs. custom `-o` output names), and monitoring open ports (`netstat`) and active processes (`ps`) on Linux.
