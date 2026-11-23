# Report on LAB 5

## Part 1: Processes

### 1. How many states could has a process in Linux?

In modern Linux kernels, a process can exist in **7 active states** (plus 1 legacy state `W` no longer used since Linux 2.6), represented by single-character state codes in `ps` and `/proc/[PID]/stat`:

* **`R` (Running / Runnable):** Currently executing on a CPU core or waiting in the run queue to be scheduled.
* **`S` (Interruptible Sleep):** Waiting for an event or resource (such as user input or a timer); can be woken up by signals.
* **`D` (Uninterruptible Sleep):** Waiting directly on hardware/disk I/O; cannot be interrupted by signals until the I/O operation finishes.
* **`T` (Stopped):** Suspended by a job-control signal (e.g., `SIGSTOP` or `Ctrl+Z`).
* **`t` (Tracing Stop):** Halted by a debugger (e.g., `gdb` or `strace`) during tracing.
* **`Z` (Zombie / Defunct):** Process execution has finished, but its exit status has not yet been read (`wait()`) by its parent process.
* **`X` (Dead):** Process is completely terminated and being removed from the process table (never visible in normal listings).
* **`I` (Idle):** Idle kernel thread (a kernel worker thread not currently bound to run).
```bash
[tim@tims-dell os-lab3]$ man ps | grep -A 14 "PROCESS STATE CODES"
PROCESS STATE CODES
     Here are the different values that the s, stat and state output specifiers (header "STAT" or "S") will display to describe the state of a process:

             D    uninterruptible sleep (usually I/O)
             I    idle kernel thread
             R    running or runnable (on run queue)
             S    interruptible sleep (waiting for an event
                  to complete)
             T    stopped by job control signal
             t    stopped by debugger during the tracing
             W    paging (not valid since Linux 2.6)
             X    dead (should never be seen)
             Z    defunct (“zombie”) process, terminated
                  but not reaped by its parent
```

---

### 2. Examine the pstree command. Make output (highlight) the chain (ancestors) of the current process.

The `pstree` command displays running processes as a hierarchical tree rooted at PID 1 (`systemd`).

* `pstree -h` highlights the current process and all of its ancestors in bold in the terminal.
* `pstree -sp $$` isolates and prints the exact ancestor chain of the current shell (`$$`) with PIDs (`-p`) and parent processes (`-s`).
```bash
[tim@tims-dell os-lab3]$ pstree -sp $$
systemd(1)---systemd(1385)---konsole(16288)---bash(16296)---pstree(17050)
```

---

### 3. What is a proc file system?

The `/proc` filesystem (`procfs`) is a **virtual pseudo-filesystem** maintained dynamically in RAM by the Linux kernel rather than stored on a physical disk (notice the `0` byte file sizes in `ls -l`). It exposes an interface to internal kernel data structures, hardware status, and active processes:

* **Process directories (`/proc/[PID]/`):** Every running process has a numbered directory matching its PID containing files like `cmdline` (launch arguments), `status` (memory, UID/GID, state), `environ` (environment variables), and `fd/` (open file descriptors).
* **System & kernel information (`/proc/cpuinfo`, `/proc/meminfo`, `/proc/version`, `/proc/sys/`):** Provides live hardware metrics and allows runtime tuning of kernel parameters via `sysctl`.
```bash
[tim@tims-dell os-lab3]$ ls -d /proc/[0-9]* | head -n 5
/proc/1
/proc/10
/proc/100
/proc/101
/proc/1017
[tim@tims-dell os-lab3]$ ls -l /proc/$$/cmdline /proc/$$/status /proc/version
-r--r--r-- 1 tim  tim  0 Nov 23 14:58 /proc/16296/cmdline
-r--r--r-- 1 tim  tim  0 Nov 23 14:58 /proc/16296/status
-r--r--r-- 1 root root 0 Nov 23 14:40 /proc/version
```

---

### 4. Print information about the processor (its type, supported technologies, etc.).

Processor architecture, model, cache topology, and supported instruction set extensions (flags such as `avx2`, `aes`, `sse4_2`, `vmx`) can be printed using `lscpu` or by reading `/proc/cpuinfo`:

* **Model:** 12th Gen Intel(R) Core(TM) i7-12700H (`x86_64`, 14 physical cores / 20 logical threads).
* **Supported Technologies:** Hardware virtualization (`VT-x` / `vmx`), AES-NI hardware encryption (`aes`), vector extensions (`avx`, `avx2`, `avx_vnni`, `sse4_1`, `sse4_2`), and SHA extensions (`sha_ni`).
```bash
[tim@tims-dell os-lab3]$ lscpu | head -n 22
Architecture:                            x86_64
CPU op-mode(s):                          32-bit, 64-bit
Address sizes:                           39 bits physical, 48 bits virtual
Byte Order:                              Little Endian
CPU(s):                                  20
On-line CPU(s) list:                     0-19
Vendor ID:                               GenuineIntel
Model name:                              12th Gen Intel(R) Core(TM) i7-12700H
CPU family:                              6
Model:                                   154
Thread(s) per core:                      2
Core(s) per socket:                      14
Socket(s):                               1
Stepping:                                3
Microcode version:                       0x43b
CPU(s) scaling MHz:                      50%
CPU max MHz:                             4700.0000
CPU min MHz:                             400.0000
BogoMIPS:                                5376.00
Flags:                                   fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb ssbd ibrs ibpb stibp ibrs_enhanced tpr_shadow flexpriority ept vpid ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid rdseed adx smap clflushopt clwb intel_pt sha_ni xsaveopt xsavec xgetbv1 xsaves split_lock_detect user_shstk avx_vnni dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp hwp_pkg_req hfi vnmi umip pku ospke waitpkg gfni vaes vpclmulqdq rdpid movdiri movdir64b fsrm md_clear serialize arch_lbr ibt flush_l1d arch_capabilities
Virtualization:                          VT-x
L1d cache:                               544 KiB (14 instances)
```

---

### 5. Use the ps command to get information about the process. The information should be as follows: the owner of the process, the arguments with which the process was launched for execution, the group owner of this process, etc.

Using `ps -eo` (custom output format), we can explicitly request PID, parent PID (`ppid`), user owner (`user`), group owner (`group`), process state (`stat`), and the full command with launch arguments (`args`).
```bash
[tim@tims-dell os-lab3]$ ps -eo pid,ppid,user,group,stat,args | head -n 15
    PID    PPID USER     GROUP    STAT COMMAND
      1       0 root     root     Ss   /usr/lib/systemd/systemd --system --deserialize=77
      2       0 root     root     S    [kthreadd]
      3       2 root     root     S    [pool_workqueue_release]
      4       2 root     root     I<   [kworker/R-rcu_gp]
      5       2 root     root     I<   [kworker/R-sync_wq]
      6       2 root     root     I<   [kworker/R-kvfree_rcu_reclaim]
      7       2 root     root     I<   [kworker/R-slub_flushwq]
      8       2 root     root     I<   [kworker/R-netns]
     10       2 root     root     I    [kworker/0:1-mm_percpu_wq]
     11       2 root     root     I<   [kworker/0:0H-kblockd]
     12       2 root     root     I    [kworker/u80:0-i915]
     13       2 root     root     I<   [kworker/R-mm_percpu_wq]
     14       2 root     root     I    [kworker/u80:1-btrfs-discard]
     15       2 root     root     S    [ksoftirqd/0]
```

---

### 6. How to define kernel processes and user processes?

Processes in Linux are divided into two categories based on execution privilege and memory space:

* **Kernel Processes (Kernel Threads):**
  * Run exclusively in **kernel space** (`Ring 0`) with full hardware access to handle low-level tasks (e.g., I/O flushing, software interrupts, RCU, memory management).
  * Spawned by `kthreadd` (**PID 2**, whose `PPID` is `0`).
  * Have **`VSZ = 0` and `RSS = 0`** (they use kernel memory directly rather than user-space virtual memory), have no controlling terminal (`TTY = ?`), and appear enclosed in **square brackets** (e.g., `[kworker/...]`, `[ksoftirqd/0]`).
* **User Processes:**
  * Run in unprivileged **user space** (`Ring 3`) and interact with hardware exclusively through system calls.
  * Descend from PID 1 (`systemd`).
  * Allocate user-space virtual and physical memory (`VSZ > 0`, `RSS > 0`) and display their executable path without brackets (e.g., `/usr/bin/konsole`).
```bash
[tim@tims-dell os-lab3]$ ps -ef | grep -E "PID|kthreadd|konsole" | head -n 10
UID          PID    PPID  C STIME TTY          TIME CMD
root           2       0  0 14:39 ?        00:00:00 [kthreadd]
tim        16288    1385  0 14:58 ?        00:00:09 /usr/bin/konsole --workdir /home/tim/UNI/os-labs/os-lab3
tim        17534   16296  0 15:18 pts/0    00:00:00 grep --color=auto -E PID|kthreadd|konsole
```

---

### 7. Print the list of processes to the terminal. Briefly describe the statuses of the processes. What condition are they in, or can they be arriving in?

Running `ps aux` prints all active processes across all users along with their `STAT` column. In addition to the primary state letter (`R`, `S`, `D`, `T`, `Z`, `I`), `ps` appends secondary condition modifiers:

* **`s`:** Session leader (e.g., `Ss` on `systemd`).
* **`<`:** High-priority process (negative nice value, e.g., `I<` on critical kernel workers).
* **`N`:** Low-priority process (positive nice value).
* **`+`:** Foreground process group on a controlling terminal (e.g., `R+`).
* **`l`:** Multi-threaded process (using `CLONE_THREAD`).
* **`L`:** Has pages locked into memory (real-time / low-latency workloads).
```bash
[tim@tims-dell os-lab3]$ ps aux | head -n 18
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.0  22324 15948 ?        Ss   14:39   0:01 /usr/lib/systemd/systemd --system --deserialize=77
root           2  0.0  0.0      0     0 ?        S    14:39   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    14:39   0:00 [pool_workqueue_release]
root           4  0.0  0.0      0     0 ?        I<   14:39   0:00 [kworker/R-rcu_gp]
root           5  0.0  0.0      0     0 ?        I<   14:39   0:00 [kworker/R-sync_wq]
root           6  0.0  0.0      0     0 ?        I<   14:39   0:00 [kworker/R-kvfree_rcu_reclaim]
root           7  0.0  0.0      0     0 ?        I<   14:39   0:00 [kworker/R-slub_flushwq]
root           8  0.0  0.0      0     0 ?        I<   14:39   0:00 [kworker/R-netns]
root          10  0.0  0.0      0     0 ?        I    14:39   0:00 [kworker/0:1-mm_percpu_wq]
root          11  0.0  0.0      0     0 ?        I<   14:39   0:00 [kworker/0:0H-kblockd]
root          12  0.6  0.0      0     0 ?        I    14:39   0:14 [kworker/u80:0-btrfs-discard]
root          13  0.0  0.0      0     0 ?        I<   14:39   0:00 [kworker/R-mm_percpu_wq]
root          14  0.7  0.0      0     0 ?        R    14:39   0:17 [kworker/u80:1+i915]
root          15  0.0  0.0      0     0 ?        S    14:39   0:00 [ksoftirqd/0]
root          16  0.0  0.0      0     0 ?        S    14:39   0:00 [ktimers/0]
root          17  0.0  0.0      0     0 ?        I    14:39   0:01 [rcu_preempt]
root          18  0.0  0.0      0     0 ?        S    14:39   0:00 [rcub/1]
```

---

### 8. Display only the processes of a specific user.

To filter processes belonging to a specific user (by username or UID), use `ps -u <username>` (or `ps -U <username>` for real UID):
```bash
[tim@tims-dell os-lab3]$ ps -u tim | head -n 15
    PID TTY          TIME CMD
   1385 ?        00:00:00 systemd
   1387 ?        00:00:00 (sd-pam)
   1403 ?        00:00:00 ksecretd
   1404 tty2     00:00:00 startplasma-way
   1473 ?        00:00:00 dbus-broker-lau
   1474 ?        00:00:00 dbus-broker
   1486 ?        00:00:00 dmemcg-booster
   1487 ?        00:00:00 kwin_wayland_wr
   1491 ?        00:01:49 kwin_wayland
   1493 ?        00:00:00 ksmserver
   1495 ?        00:00:00 kded6
   1501 ?        00:00:08 plasmashell
   1589 ?        00:00:15 pipewire
   1591 ?        00:00:02 wireplumber
```

---

### 9. What utilities can be used to analyze existing running tasks (by analyzing the help for the ps command)?

Inspecting the `SEE ALSO` section of `man ps` lists the primary related utilities for inspecting and monitoring running tasks:

* **`top`:** Real-time interactive process and system resource monitor.
* **`pgrep`:** Searches running processes by name, user, or attributes and returns matching PIDs.
* **`pstree`:** Visualizes the running process hierarchy as a tree.
* **`proc` (`/proc` filesystem):** Direct kernel interface exposing raw per-process metrics and state files.
```bash
[tim@tims-dell os-lab3]$ man ps | grep -A 15 "SEE ALSO"
SEE ALSO
     pgrep(1), pstree(1), top(1), strftime(3), proc(5), capabilities(7).
```

---

### 10. What information does top command display?

The `top` command provides a real-time, dynamic view of system performance and active processes, split into two sections:

1. **Summary Area (Top 5 Lines):**
   * **Line 1 (`top`):** Current time, system uptime, active logged-in users, and CPU load averages (1, 5, and 15 minutes).
   * **Line 2 (`Tasks`):** Total number of processes broken down by state (`running`, `sleep`, `d-sleep`, `stopped`, `zombie`).
   * **Line 3 (`%Cpu(s)`):** Percentage of CPU time spent in user space (`us`), kernel/system space (`sy`), niced processes (`ni`), idle (`id`), I/O wait (`wa`), hardware interrupts (`hi`), software interrupts (`si`), and hypervisor steal time (`st`).
   * **Line 4 (`MiB Mem`):** Physical RAM usage (`total`, `free`, `used`, `buff/cache`).
   * **Line 5 (`MiB Swap`):** Swap/zram usage (`total`, `free`, `used`, `avail Mem`).
2. **Process Table Columns:**
   * `PID` (Process ID), `USER` (Owner), `PR` (Kernel scheduling priority), `NI` (Nice value), `VIRT` (Virtual memory), `RES` (Resident physical memory), `SHR` (Shared memory), `S` (Process state), `%CPU`, `%MEM`, `TIME+` (Cumulative CPU time), and `COMMAND`.
```bash
[tim@tims-dell os-lab3]$ top -b -n 1 | head -n 18
top - 15:20:13 up 40 min,  1 user,  load average: 0.31, 0.34, 0.35
Tasks: 505 total, 2 running, 503 sleep, 0 d-sleep, 0 stopped, 0 zombie
%Cpu(s):  0.0 us,  0.5 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.2 hi,  0.0 si,  0.0 st 
MiB Mem :  31768.7 total,   8419.5 free,   7557.1 used,  18133.8 buff/cache     
MiB Swap:  31768.0 total,  31765.9 free,      2.1 used.  24211.6 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
    214 root     -51   0       0      0      0 S   4.9   0.0   0:20.74 irq/127+
    909 root       0 -20       0      0      0 I   4.9   0.0   0:01.23 kworker+
   1491 tim       -2 -12 3081220 485520 380624 S   4.9   1.5   1:54.36 kwin_wa+
   2128 tim       25   5 1456.4g 499308 204588 S   4.9   1.5   1:23.96 Discord
  13926 tim       16  -4   12.6g 748992 346160 S   4.9   2.3   2:14.41 zen-bin
  14934 tim       16  -4 3870016 735824 162488 S   4.9   2.3   0:50.20 Isolate+
      1 root      20   0   22324  15948  11360 S   0.0   0.0   0:01.71 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kthreadd
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_wo+
      4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
      5 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
```

---

### 11. Display the processes of the specific user using the top command.

Pass the `-u <username>` flag when launching `top` (or press `u` inside a running `top` session and type the username):
```bash
[tim@tims-dell os-lab3]$ top -u tim -b -n 1 | head -n 15
top - 15:20:16 up 40 min,  1 user,  load average: 0.29, 0.33, 0.35
Tasks: 505 total, 1 running, 504 sleep, 0 d-sleep, 0 stopped, 0 zombie
%Cpu(s):  0.2 us,  0.2 sy,  0.0 ni, 99.0 id,  0.0 wa,  0.2 hi,  0.0 si,  0.0 st 
MiB Mem :  31768.7 total,   8388.4 free,   7587.8 used,  18162.2 buff/cache     
MiB Swap:  31768.0 total,  31765.9 free,      2.1 used.  24180.9 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  14934 tim       16  -4 3870016 738632 162488 S   4.9   2.3   0:50.31 Isolate+
  17640 tim       16  -4   11264   6232   4088 R   4.9   0.0   0:00.01 top
   1385 tim       20   0   20692  13764  10944 S   0.0   0.0   0:00.79 systemd
   1387 tim       20   0   20176   3988   2336 S   0.0   0.0   0:00.00 (sd-pam)
   1403 tim       30  10  413052  61840  53260 S   0.0   0.2   0:00.10 ksecretd
   1404 tim       36  16  215120  34956  29372 S   0.0   0.1   0:00.01 startpl+
   1473 tim       30  10    8076   4164   3788 S   0.0   0.0   0:00.00 dbus-br+
   1474 tim       30  10    7444   5328   2704 S   0.0   0.0   0:00.33 dbus-br+
```

---

### 12. What interactive commands can be used to control the top command? Give a couple of examples.

While `top` is running interactively in the terminal, single-key shortcuts control its view and behavior:

* **`h` or `?`:** Displays the built-in interactive help screen.
* **`k`:** Prompts for a `PID` and signal number (default `15` / `SIGTERM`) to kill a process directly from `top`.
* **`r`:** Renices a process (prompts for `PID` and a new nice value).
* **`u`:** Filters the display to show only processes owned by a specified user.
* **`c`:** Toggles between showing the short command name (`zen-bin`) and the full command path with launch arguments.
* **`V`:** Toggles forest/tree view mode to show parent-child process hierarchy.
* **`q`:** Exits `top`.

---

### 13. Sort the contents of the processes window using various parameters (for example, the amount of processor time taken up, etc.)

In interactive mode, sorting is changed via hotkeys (`M` for `%MEM`, `P` for `%CPU`, `T` for `TIME+`, `N` for `PID`, or `F` to open the interactive field selector). From the CLI, the `-o <FIELD>` flag sorts by any column:
```bash
[tim@tims-dell os-lab3]$ top -o %MEM -b -n 1 | head -n 14
top - 15:20:22 up 40 min,  1 user,  load average: 0.34, 0.34, 0.35
Tasks: 505 total, 2 running, 503 sleep, 0 d-sleep, 0 stopped, 0 zombie
%Cpu(s):  0.0 us,  0.2 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.5 hi,  0.0 si,  0.0 st 
MiB Mem :  31768.7 total,   8384.3 free,   7591.4 used,  18134.9 buff/cache     
MiB Swap:  31768.0 total,  31765.9 free,      2.1 used.  24177.4 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  13926 tim       16  -4   12.6g 748984 346160 S   0.0   2.3   2:14.58 zen-bin
  14934 tim       16  -4 3870016 744084 162488 S   4.9   2.3   0:50.47 Isolate+
   2128 tim       25   5 1456.4g 518548 204596 S   0.0   1.6   1:24.00 Discord
  14475 tim       16  -4 8089420 501784 135172 S   0.0   1.5   0:05.31 Isolate+
   1501 tim       14  -6 2902460 499752 253736 S   0.0   1.5   0:08.46 plasmas+
   1491 tim       -2 -12 3081236 486420 381520 S   4.9   1.5   1:55.08 kwin_wa+
  14650 tim       16  -4 3450456 459708 139760 S   4.9   1.4   1:02.86 Isolate+
[tim@tims-dell os-lab3]$ top -o TIME+ -b -n 1 | head -n 14
top - 15:20:26 up 40 min,  1 user,  load average: 0.40, 0.35, 0.36
Tasks: 505 total, 2 running, 503 sleep, 0 d-sleep, 0 stopped, 0 zombie
%Cpu(s):  0.2 us,  0.2 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.2 hi,  0.0 si,  0.0 st 
MiB Mem :  31768.7 total,   8372.8 free,   7602.2 used,  18155.6 buff/cache     
MiB Swap:  31768.0 total,  31765.9 free,      2.1 used.  24166.6 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  13926 tim       16  -4   12.6g 748992 346160 S   0.0   2.3   2:14.67 zen-bin
   1491 tim       -2 -12 3101652 486420 381520 S   0.0   1.5   1:55.42 kwin_wa+
   2128 tim       25   5 1456.4g 520340 204596 S   0.0   1.6   1:24.03 Discord
  14650 tim       16  -4 3450456 459456 139760 S   0.0   1.4   1:02.92 Isolate+
  14934 tim       16  -4 3875136 742992 162488 S   4.9   2.3   0:50.61 Isolate+
  13658 tim        8 -12 2385620 335796 194104 S   0.0   1.0   0:33.42 easyeff+
  13634 tim       20   0 1097516 113860  85588 S   0.0   0.4   0:21.58 qpwgraph
```

---

### 14. Concept of priority, what commands are used to set priority?

In Linux, CPU scheduling priority determines how much processor time a process receives relative to other runnable tasks:

* **Nice Value (`NI`):** User-space priority adjustment ranging from **`-20`** (highest priority / most favorable) to **`+19`** (lowest priority / least favorable), with **`0`** as the default. Regular users can only increase the nice value (lower priority); lowering `NI` below `0` requires `root` (`CAP_SYS_NICE`).
* **Kernel Priority (`PR` / `PRI`):** The internal priority used by the Linux scheduler (for standard tasks, `PR = 20 + NI`; real-time tasks use negative values like `-51`).

**Commands used to set priority:**

* **`nice -n <value> <command>`:** Launches a new process with a modified nice value (offset from the parent shell's nice value; note that on CachyOS the parent shell starts at `NI = -4`, so `nice -n 10` yields `NI = 6`).
* **`renice -n <value> -p <PID>`:** Alters the nice value of an already running process by PID, PGID (`-g`), or user (`-u`).
```bash
[tim@tims-dell os-lab3]$ nice -n 10 sleep 60 &
[1] 17703
[tim@tims-dell os-lab3]$ ps -o pid,ni,pri,stat,comm -p $!
    PID  NI PRI STAT COMMAND
  17703   6  13 SN   sleep
[tim@tims-dell os-lab3]$ renice -n 15 -p $!
17703 (process ID) old priority 6, new priority 15
[tim@tims-dell os-lab3]$ ps -o pid,ni,pri,stat,comm -p $!
    PID  NI PRI STAT COMMAND
  17703  15   4 SN   sleep
[tim@tims-dell os-lab3]$ kill -15 $!
```

---

### 15. Can I change the priority of a process using the top command? If so, how?

**Yes.** Inside an active `top` session, you can change the nice value (`NI`) of any running process interactively:

1. Press **`r`** (renice).
2. Enter the target **`PID`** when prompted (`PID to renice [default pid = ...]`) and press `Enter`.
3. Enter the new **`NI` value** (`-20` to `19`) and press `Enter` (negative values require running `sudo top`).

---

### 16. Examine the kill command. How to send with the kill command process control signal? Give an example of commonly used signals.

Despite its name, `kill` sends **software signals** to processes (`kill -<SIGNAL> <PID>` or `kill -s <SIGNAL> <PID>`), rather than only terminating them. Available signals are listed with `kill -l`.

**Commonly used signals:**

* **`SIGHUP` (`1`):** Hangup — notifies a daemon to reload its configuration files without restarting.
* **`SIGINT` (`2`):** Interrupt — sent by `Ctrl+C` to cleanly interrupt a foreground process.
* **`SIGKILL` (`9`):** Force Kill — immediately terminates a process at the kernel level; cannot be caught, blocked, or ignored.
* **`SIGTERM` (`15`):** Terminate (default signal if none is specified) — requests a graceful shutdown so the process can close files and clean up.
* **`SIGCONT` (`18`):** Continue — resumes a stopped process.
* **`SIGSTOP` (`19`) / `SIGTSTP` (`20`):** Pauses/suspends a process (`SIGTSTP` is sent by `Ctrl+Z` and can be caught; `SIGSTOP` cannot).
```bash
[tim@tims-dell os-lab3]$ kill -15 $!
[tim@tims-dell os-lab3]$ kill -l
 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP
 6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR1
11) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM
16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP
```

---

### 17. Commands jobs, fg, bg, nohup. What are they for? Use the sleep, yes command to demonstrate the process control mechanism with fg, bg.

Bash job-control utilities manage foreground and background tasks within a terminal session:

* **`jobs`:** Lists all active background and suspended jobs in the current shell along with their job IDs (`[1]`, `[2]`, etc.) and statuses (`Running`, `Stopped`).
* **`bg %<job_id>`:** Resumes a suspended (`Stopped`) job in the background.
* **`fg %<job_id>`:** Moves a background or suspended job into the foreground and connects it to terminal keyboard input.
* **`nohup <command> &`:** Runs a command immune to `SIGHUP` (hangup) signals so it continues running even after the terminal emulator is closed, redirecting `stdout`/`stderr` to `nohup.out`.
```bash
[tim@tims-dell os-lab3]$ yes > /dev/null
^Z
[1]+  Stopped                    yes > /dev/null
[tim@tims-dell os-lab3]$ sleep 100 &
[2] 17726
[tim@tims-dell os-lab3]$ jobs -l
[1]+ 17721 Stopped                    yes > /dev/null
[2]- 17726 Running                    sleep 100 &
[tim@tims-dell os-lab3]$ bg %1
[1]+ yes > /dev/null &
[tim@tims-dell os-lab3]$ jobs -l
[1]- 17721 Running                    yes > /dev/null &
[2]+ 17726 Running                    sleep 100 &
[tim@tims-dell os-lab3]$ fg %1
yes > /dev/null
^C
[tim@tims-dell os-lab3]$ kill %2
[tim@tims-dell os-lab3]$ nohup sleep 30 &
[3] 17745
[2]   Terminated                 sleep 100
nohup: ignoring input and appending output to 'nohup.out'
[tim@tims-dell os-lab3]$ jobs
[3]+  Running                    nohup sleep 30 &
```

---

## Part 2: OpenSSH and Network Traffic Analysis

### 1. Configure an SSH connection between Windows and Linux OS. Ensure the SSH client and server are configured on both operating systems to enable bidirectional SSH access.

Both **CachyOS Linux (`tims-dell`)** and **Windows 11 / Tiny11 (`DESKTOP-MK8TDOK`)** were configured with OpenSSH Client and OpenSSH Server (`sshd`) listening on TCP port `22`, enabling bidirectional SSH access across the local network (`ssh tim@<linux-ip>` from Windows and `ssh tim@<windows-ip>` from Linux).

#### A. Linux Configuration (CachyOS — `tims-dell`)
```bash
[tim@tims-dell os-lab3]$ cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
[tim@tims-dell os-lab3]$ chmod 600 ~/.ssh/authorized_keys
[tim@tims-dell os-lab3]$ sudo systemctl enable --now sshd
Created symlink '/etc/systemd/system/multi-user.target.wants/sshd.service' → '/usr/lib/systemd/system/sshd.service'.
[tim@tims-dell os-lab3]$ ssh tim@localhost "hostname && systemctl is-active sshd"
tims-dell
active
```

#### B. Windows Configuration (Tiny11 — `DESKTOP-MK8TDOK`)
```powershell
PS C:\Users\tim> Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
Online        : True
RestartNeeded : False

PS C:\Users\tim> Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Online        : True
RestartNeeded : False

PS C:\Users\tim> Start-Service sshd
PS C:\Users\tim> Set-Service -Name sshd -StartupType Automatic
PS C:\Users\tim> Get-Service sshd

Status   Name               DisplayName
------   ----               -----------
Running  sshd               OpenSSH SSH Server

PS C:\Users\tim> Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP" | Select-Object Name, Enabled, Direction, Action

Name                  Enabled Direction Action
----                  ------- --------- ------
OpenSSH-Server-In-TCP    True   Inbound  Allow

PS C:\Users\tim> ssh -V
OpenSSH_for_Windows_9.5p2, LibreSSL 3.8.2

PS C:\Users\tim> ssh $env:USERNAME@localhost "hostname && whoami"
tim@localhost's password:
DESKTOP-MK8TDOK
desktop-mk8tdok\tim
```

---

### 2. Implement basic SSH settings to increase the security of the client-server connection (at least 5 settings).

To harden the OpenSSH server (`sshd`), a dedicated drop-in configuration file `/etc/ssh/sshd_config.d/99-hardening.conf` was created with 7 security restrictions:

1. **`PermitRootLogin no`:** Blocks direct root login over SSH, forcing administrators to authenticate as an unprivileged user and elevate privileges via `sudo`.
2. **`PasswordAuthentication no`:** Disables password-based authentication to eliminate brute-force and credential-stuffing attacks.
3. **`PubkeyAuthentication yes`:** Enforces asymmetric cryptographic key-pair authentication.
4. **`PermitEmptyPasswords no`:** Explicitly forbids logins for accounts with empty passwords.
5. **`MaxAuthTries 3`:** Limits authentication attempts per connection to 3 before disconnecting.
6. **`X11Forwarding no`:** Disables remote GUI forwarding to reduce the attack surface.
7. **`AllowUsers tim`:** Whitelists only the `tim` user account for SSH access.
```bash
[tim@tims-dell os-lab3]$ sudo tee /etc/ssh/sshd_config.d/99-hardening.conf << 'EOF_CFG'
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
X11Forwarding no
AllowUsers tim
EOF_CFG
[tim@tims-dell os-lab3]$ sudo ssh-keygen -A
ssh-keygen: generating new host keys: RSA ECDSA ED25519 MLDSA44-ED25519 
[tim@tims-dell os-lab3]$ sudo sshd -t && echo "sshd syntax OK"
sshd syntax OK
```

---

### 3. List the options for choosing keys for encryption in SSH. Implement 3 of them.

OpenSSH (`ssh-keygen -t`) supports the following asymmetric key algorithms:

* **`ed25519`:** Modern elliptic-curve signature algorithm (EdDSA over Curve25519); default and recommended for high security and speed with compact 256-bit keys.
* **`ecdsa`:** Elliptic Curve Digital Signature Algorithm using NIST curves (`256`, `384`, or `521` bits).
* **`rsa`:** Classic Rivest–Shamir–Adleman algorithm based on integer factorization (typically `3072` or `4096` bits; uses `rsa-sha2-256`/`512`).
* **`ed25519-sk` / `ecdsa-sk`:** Hardware-backed FIDO2/U2F security key variants.
* **`mldsa44-ed25519`:** Post-quantum hybrid signature algorithm combining ML-DSA-44 with Ed25519 (introduced in OpenSSH 10.x).

**Implementation of 3 key types (`ed25519`, `ecdsa`, `rsa`):**
```bash
[tim@tims-dell os-lab3]$ ssh-keygen -t ed25519 -f /tmp/ssh_keys_lab/id_ed25519 -N "" -C "lab5-ed25519"
Generating public/private ed25519 key pair.
Your identification has been saved in /tmp/ssh_keys_lab/id_ed25519
Your public key has been saved in /tmp/ssh_keys_lab/id_ed25519.pub
The key fingerprint is:
SHA256:AIvXuFYcOhihaDw491glo+XABlXHrA8jk5fYitoDM7o lab5-ed25519

[tim@tims-dell os-lab3]$ ssh-keygen -t ecdsa -b 521 -f /tmp/ssh_keys_lab/id_ecdsa -N "" -C "lab5-ecdsa"
Generating public/private ecdsa key pair.
Your identification has been saved in /tmp/ssh_keys_lab/id_ecdsa
Your public key has been saved in /tmp/ssh_keys_lab/id_ecdsa.pub
The key fingerprint is:
SHA256:ENnEog9m8/OQxcfwtjw4LikHypuKBWFbANe5liXg/Zs lab5-ecdsa

[tim@tims-dell os-lab3]$ ssh-keygen -t rsa -b 4096 -f /tmp/ssh_keys_lab/id_rsa -N "" -C "lab5-rsa"
Generating public/private rsa key pair.
Your identification has been saved in /tmp/ssh_keys_lab/id_rsa
Your public key has been saved in /tmp/ssh_keys_lab/id_rsa.pub
The key fingerprint is:
SHA256:cFihAwXZwxs02dpnAFVhyvpY2H3N5ssYfFEbpcLKqeo lab5-rsa

[tim@tims-dell os-lab3]$ for f in /tmp/ssh_keys_lab/*.pub; do ssh-keygen -lf "$f"; done
521 SHA256:ENnEog9m8/OQxcfwtjw4LikHypuKBWFbANe5liXg/Zs lab5-ecdsa (ECDSA)
256 SHA256:AIvXuFYcOhihaDw491glo+XABlXHrA8jk5fYitoDM7o lab5-ed25519 (ED25519)
4096 SHA256:cFihAwXZwxs02dpnAFVhyvpY2H3N5ssYfFEbpcLKqeo lab5-rsa (RSA)
```

---

### 4. Implement port forwarding for the SSH client from the host machine to the guest Linux virtual machine behind NAT.

Using QEMU's user-mode networking (`-netdev user`), host TCP port `2222` was forwarded to port `22` on the Alpine Linux guest VM behind NAT (`10.0.2.15/24`):
```bash
# QEMU NAT port forwarding configuration
qemu-system-x86_64 -machine accel=kvm:tcg -m 512M -smp 2 \
  -cdrom alpine-virt-x86_64.iso -boot d -nographic \
  -netdev user,id=net0,hostfwd=tcp::2222-:22,hostfwd=tcp::2323-:23,hostfwd=tcp::5130-:513 \
  -device virtio-net-pci,netdev=net0

# Connecting from the CachyOS host to the NAT guest via forwarded port 2222
[tim@tims-dell os-lab3]$ ssh -o StrictHostKeyChecking=no -p 2222 labuser@127.0.0.1 "hostname && ip -4 addr show eth0 | grep inet"
Warning: Permanently added '[127.0.0.1]:2222' (ED25519) to the list of known hosts.
labuser@127.0.0.1's password: 
localhost
    inet 10.0.2.15/24 scope global eth0
```

---

### 5. Monitor the network traffic generated by the OpenSSH client and server while establishing a connection and authorizing on the server using Wireshark/tcpdump. Compare it with telnet and rlogin.

Traffic on the loopback interface (`lo`) was captured with `tcpdump` while authenticating as `labuser` (`labpass123`) over **SSH** (port `2222`), **Telnet** (port `2323`), and **rlogin** (port `5130`):
```bash
[tim@tims-dell os-lab3]$ tcpdump -r /tmp/lab5_capture.pcap -nn -A | grep -E "SSH-2.0|labuser|labpass123|Password" | head -n 35
reading from file /tmp/lab5_capture.pcap, link-type EN10MB (Ethernet), snapshot length 262144
4b.C.N..SSH-2.0-OpenSSH_10.6
.N..4b.CSSH-2.0-OpenSSH_10.3
.c....;.SSH-2.0-OpenSSH_10.6
..;..c..SSH-2.0-OpenSSH_10.3
.^......SSH-2.0-OpenSSH_10.6
.....^..SSH-2.0-OpenSSH_10.3
...m....rlogin -p 5130 -l labuser 127.0.0.1
..~@...mlogin -p 5130 -l labuser 127.0.0.1
Password: 
........labpass123
...d....rlogin -p 5130 -l labuser 127.0.0.1
...4...drlogin -p 5130 -l labuser 127.0.0.1
Password: 
........labuser
........labuser
Password: 
........labpass123
3..S..tV.tim.labuser.xterm-256color/38400.
..tW3..S.Password: 
....$..MSSH-2.0-OpenSSH_10.6
$..T....SSH-2.0-OpenSSH_10.3
Password: 
```

**Protocol Comparison:**

| Feature | OpenSSH (`ssh`, Port 22) | Telnet (`telnet`, Port 23) | Remote Login (`rlogin`, Port 513) |
| --- | --- | --- | --- |
| **Encryption** | **End-to-end encrypted** (Diffie-Hellman key exchange + symmetric cipher after `SSH-2.0` banner negotiation). | **None** — transmits all data in unencrypted ASCII plaintext. | **None** — transmits all data in unencrypted ASCII plaintext. |
| **Credential Exposure** | Neither `labuser` nor `labpass123` appears in packet payloads. | Both `labuser` and `labpass123` are visible character-by-character in packet dumps. | Client/server usernames (`tim`, `labuser`) and password bytes are visible in plaintext. |
| **Integrity & Host Auth** | Cryptographic MACs prevent tampering; server host keys prevent MitM spoofing. | No integrity checks or server identity verification. | Relies on weak IP/`.rhosts` trust; vulnerable to spoofing and hijacking. |

