# TASK5.3
## Part1
### 1. How many states could has a process in Linux?

#### Solution 
A Linux process typically has 5 main states:

Running / Runnable (R): Currently executing on the CPU or waiting in the run queue.

Interruptible Sleep (S): Waiting for an event or condition (e.g., I/O completion or a signal) to continue.

Uninterruptible Sleep (D): Waiting directly on hardware or disk I/O; cannot be interrupted by signals until the operation finishes.

Stopped (T / t): Suspended by a job control signal (such as SIGSTOP or Ctrl+Z) or traced by a debugger.

Zombie / Defunct (Z): Finished execution, but its exit status has not yet been read by its parent process. (Note: Linux also internally defines X for Dead and I for Idle kernel threads).

### 2. Examine the pstree command. Make output (highlight) the chain (ancestors) of the current
process.

#### Solution 
pstree displays running processes as a tree structure showing parent-child relationships. Passing -s displays the parent/ancestor chain of a specified PID, and -h highlights the current process and its ancestors (pstree -sh $$).

![alt text](image.png)

### 3. What is a proc file system?

#### Solution 
The /proc file system is a virtual (pseudo) file system in Linux that resides in memory rather than on disk. It acts as an interface to kernel data structures, exposing real-time information about system hardware, kernel parameters, and every running process (organized in numbered directories matching each process's PID).

![alt text](image-1.png)

### 4. Print information about the processor (its type, supported technologies, etc.).

#### Solution 
Processor details can be printed using lscpu or by reading /proc/cpuinfo. Both display the CPU architecture, model name, core and thread counts, clock speeds, cache sizes, and supported technologies/flags (such as virtualization vmx/svm, avx, and aes).

![alt text](image-3.png)

![alt text](image-2.png)

### 5. Use the ps command to get information about the process. The information should be as
follows: the owner of the process, the arguments with which the process was launched for
execution, the group owner of this process, etc.

#### Solution 
The ps command reports a snapshot of active processes. Using custom output formatting (ps -eo user,group,pid,ppid,stat,args), it displays the user owner (user), group owner (group), process ID (pid), parent process ID (ppid), state (stat), and full launch arguments (args).

![alt text](image-4.png)

### 6. How to define kernel processes and user processes?

#### Solution 
User processes run in user space, are started by users or system services, have a user-space memory map, and have a non-zero parent PID (descendants of init/systemd, PID 1).
Kernel processes (kernel threads) run strictly in kernel space to manage background OS tasks (such as memory flushing or hardware interrupts). They are spawned by kthreadd (PID 2) and appear enclosed in square brackets [...] in ps output.

![alt text](image-5.png)

![alt text](image-6.png)

### 7. Print the list of processes to the terminal. Briefly describe the statuses of the processes.
What condition are they in, or can they be arriving in?

#### Solution 
Running ps aux or ps -ef prints the list of active processes. The STAT column shows their current state (R running/runnable, S interruptible sleep, D uninterruptible sleep, T stopped, Z zombie) along with condition modifiers such as < (high priority), N (low priority), s (session leader), l (multi-threaded), and + (in the foreground process group).

![alt text](image-7.png)

### 8. Display only the processes of a specific user.

#### Solution 
Processes belonging to a specific user are displayed using ps -u <username> (or ps -U <username>).

![alt text](image-8.png)

### 9. What utilities can be used to analyze existing running tasks (by analyzing the help for the ps
command)?

#### Solution 
The help and manual pages for ps (ps --help all / man ps) reference related task-analysis utilities from the procps suite, including top, htop, pgrep, pkill, pstree, kill, and vmstat.

![alt text](image-9.png)

### 10. What information does top command display?

#### Solution 
top displays a dynamic, real-time overview of the system: system uptime, logged-in users, load averages, task counts (total, running, sleeping, stopped, zombie), CPU utilization percentages (user, system, nice, idle, I/O wait), RAM and Swap memory usage, and a live updating table of running processes.

![alt text](image-12.png)

### 11. Display the processes of the specific user using the top command.

#### Solution 
Run top -u <username> from the terminal, or press u while top is running and enter the username.

![alt text](image-11.png)

### 12. What interactive commands can be used to control the top command? Give a couple of
examples.

#### Solution 
top accepts single-key interactive commands while running, for example:

k — Kill a process by entering its PID and signal.

r — Renice (change the priority of) a process.

u — Filter processes by a specific user.

M — Sort processes by memory usage.

P — Sort processes by CPU usage.

![alt text](image-14.png)

q — Quit top.

![alt text](image-13.png)



### 13. Sort the contents of the processes window using various parameters (for example, the
amount of processor time taken up, etc.)

#### Solution 
Inside top, processes can be sorted by pressing T (processor time / TIME+), P (CPU usage), M (memory usage), or N (PID). You can also press Shift+F to open the fields menu, highlight any parameter with the arrow keys, and press s to sort by it.

![alt text](image-15.png)

### 14. Concept of priority, what commands are used to set priority?

#### Solution 
Linux scheduling priority determines how much CPU time a process receives relative to others. User-space priority is controlled via the niceness (NI) value, which ranges from -20 (highest priority) to 19 (lowest priority), with 0 as default.

nice starts a new process with a specified priority (nice -n 10 <command>).

renice changes the priority of an already running process (renice -n 5 -p <PID>).

![alt text](image-16.png)

### 15. Can I change the priority of a process using the top command? If so, how?

#### Solution 
Yes. While top is running, press r, type the PID of the target process and press Enter, then enter the new nice value (e.g., 5 or -5, requiring sudo privileges for negative values) and press Enter.

![alt text](image-18.png)

![alt text](image-17.png)

### 16. Examine the kill command. How to send with the kill command
process control signal? Give an example of commonly used signals.

#### Solution 
The kill command sends inter-process communication (IPC) signals to processes using the syntax kill -<SIGNAL> <PID>. Commonly used signals include:

SIGTERM (15) — Graceful termination (default if no signal is specified).

SIGKILL (9) — Forceful immediate termination (cannot be caught or ignored).

SIGHUP (1) — Hangup / reload daemon configuration files.

SIGSTOP (19) / SIGCONT (18) — Pause and resume a process.

![alt text](image-19.png)

### 17. Commands jobs, fg, bg, nohup. What are they for? Use the sleep, yes command to
demonstrate the process control mechanism with fg, bg.

#### Solution 
jobs: Lists active background and stopped jobs in the current shell session.

fg: Moves a background or stopped job to the foreground.

bg: Resumes a stopped job in the background.

nohup: Runs a command immune to SIGHUP (hangup) signals so it continues running after the terminal is closed or the user logs out.

Demonstration: Running yes > /dev/null and pressing Ctrl+Z suspends the job; bg %1 resumes it in the background; jobs shows its running status; fg %1 brings it back to the foreground so it can be terminated with Ctrl+C. Similarly, sleep 200 & starts directly in the background and can be managed with jobs and fg.

![alt text](image-20.png)

![alt text](image-21.png)

## Part2
### 1. Check the implementability of the most frequently used OPENSSH commands in the MS
Windows operating system. (Description of the expected result of the commands +
screenshots: command – result should be presented)

#### Solution 
Windows 10/11 includes the OpenSSH Client natively in PowerShell and Command Prompt. The most frequently used commands and their expected results are:   ssh user@host — Connects to a remote SSH server and opens an interactive shell session.ssh-keygen — Generates a public/private authentication key pair in C:\Users\<Username>\.ssh\.scp file.txt user@host:/path/ — Securely copies files over an encrypted SSH tunnel between Windows and a remote host.sftp user@host — Opens an interactive encrypted file transfer session.ssh-agent / ssh-add — Stores decrypted private keys in memory for single sign-on across sessions.  

### 2. Implement basic SSH settings to increase the security of the client-server connection (at least

#### Solution 
Editing /etc/ssh/sshd_config and restarting the ssh service hardens the server:

PermitRootLogin no — Prevents direct login as the root user.

PasswordAuthentication no (with PubkeyAuthentication yes) — Disables password logins and enforces SSH key authentication.

MaxAuthTries 3 — Limits the number of authentication attempts per connection.

Port 2222 — Changes SSH from default port 22 to reduce automated scanning noise.

![alt text](image-23.png)

![alt text](image-22.png)

### 3. List the options for choosing keys for encryption in SSH. Implement 3 of them.

#### Solution 
ssh-keygen -t <type> supports the following asymmetric key algorithms:

ed25519 — Modern EdDSA elliptic-curve cryptography; compact keys, fast, and recommended by default (ssh-keygen -t ed25519).

rsa — Traditional asymmetric algorithm; recommended at 4096 bits (ssh-keygen -t rsa -b 4096).

ecdsa — Elliptic Curve Digital Signature Algorithm (ssh-keygen -t ecdsa -b 521).

dsa — Legacy Digital Signature Algorithm (deprecated for security reasons).

![alt text](image-24.png)

### 4. Implement port forwarding for the SSH client from the host machine to the guest Linux
virtual machine behind NAT.

#### Solution 
Hypervisor NAT Port Forwarding: In VirtualBox/VMware NAT network settings, map Host IP 127.0.0.1 Port 2222 to Guest IP (e.g., 10.0.2.15) Port 22. Then connect from the host via ssh -p 2222 user@127.0.0.1.

SSH Local Port Forwarding (-L): Forward a local port on the host to a service running inside the guest VM using ssh -L 8080:127.0.0.1:80 -p 2222 user@127.0.0.1.

![alt text](image-26.png)

![alt text](image-25.png)

### 5*. Intercept (capture) traffic (tcpdump, wireshark) while authorizing the remote client on the
server using ssh, telnet, rlogin. Analyze the result.

#### Solution 
Telnet and rlogin: Both protocols transmit all session traffic—including usernames, passwords, and executed commands—in unencrypted cleartext. Inspecting the TCP stream in Wireshark (Follow -> TCP Stream) or tcpdump -A reveals the exact login credentials in plain ASCII.

SSH: After an initial plaintext protocol banner and cryptographic key exchange, all authentication and session packets are encrypted (SSHv2 Encrypted Packet), preventing anyone sniffing the network from reading passwords or commands.

