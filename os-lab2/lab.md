# Report on LAB 3-4

## Task 1: User and Group Administration

### 1. Analyze the structure of the /etc/passwd and /etc/group file, what fields are present in it, what users exist on the system? Specify several pseudo-users, how to define them?

The `/etc/passwd` file contains text records for all users on the system. Each line consists of 7 fields separated by colons (`:`):
`username:password_flag:UID:GID:GECOS:home_directory:shell`

1. **username**: User's login name.
2. **password_flag**: `x` (indicates that the encrypted password hash is stored in `/etc/shadow`).
3. **UID**: Numerical User Identifier.
4. **GID**: Numerical Primary Group Identifier.
5. **GECOS**: User information/comment field (full name, office number, etc.).
6. **home_directory**: Path to the user's home directory.
7. **shell**: Default login shell (e.g., `/bin/bash` or `/usr/bin/nologin`).

The `/etc/group` file defines user groups. Each record consists of 4 fields:
`group_name:password_flag:GID:user_list`

1. **group_name**: Name of the group.
2. **password_flag**: `x` (group password stored in `/etc/gshadow`).
3. **GID**: Numerical Group Identifier.
4. **user_list**: Comma-separated list of secondary group members.

**Pseudo-users (System Accounts):**
Non-human accounts created to run system daemons and services with minimal required privileges (e.g., `bin`, `daemon`, `nobody`, `mail`, `dbus`, `systemd-coredump`).

How to identify them:

* UID < 1000 (on most modern Linux distributions).
* Home directory is typically set to `/`, `/dev/null`, or `/var/empty`.
* Default shell is set to `/usr/bin/nologin` or `/bin/false`.

```bash
[tim@tims-dell ~]$ head -n 10 /etc/passwd
root:x:0:0::/root:/usr/bin/bash
bin:x:1:1::/:/usr/bin/nologin
daemon:x:2:2::/:/usr/bin/nologin
mail:x:8:12::/var/spool/mail:/usr/bin/nologin
ftp:x:14:11::/srv/ftp:/usr/bin/nologin
http:x:33:33::/srv/http:/usr/bin/nologin
nobody:x:65534:65534:Kernel Overflow User:/:/usr/bin/nologin
dbus:x:81:81:System Message Bus:/:/usr/bin/nologin
systemd-coredump:x:979:979:systemd Core Dumper:/:/usr/bin/nologin
systemd-imds:x:978:978:systemd Instance Metadata:/:/usr/bin/nologin

[tim@tims-dell ~]$ head -n 10 /etc/group
root:x:0:brltty,root
sys:x:3:bin,tim
mem:x:8:
ftp:x:11:
mail:x:12:
log:x:19:
smmsp:x:25:
proc:x:26:
games:x:50:
lock:x:54:
```

---

### 2. What are the uid ranges? What is UID? How to define it?

**UID (User Identifier)** is a unique numerical value assigned by the Linux kernel to each user account to differentiate users and enforce permission controls over system resources.

**UID Ranges:**

* **0**: Reserved for the `root` account (superuser with unrestricted privileges).
* **1 – 999** (or 1 – 499 in legacy systems): System/pseudo-users (services and daemons).
* **1000 – 60000** (and higher): Regular user accounts.
* **65534**: The `nobody` pseudo-user (kernel overflow / unprivileged user).

**How to determine UID:**
Use the `id` command or inspect the `/etc/passwd` file.

```bash
[tim@tims-dell ~]$ id -u
1000
[tim@tims-dell ~]$ id
uid=1000(tim) gid=1000(tim) groups=1000(tim),3(sys),90(network),957(nopasswdlogin),966(realtime),980(rfkill),982(users),983(video),984(uucp),985(storage),989(lp),995(audio),998(wheel)
[tim@tims-dell ~]$ id root
uid=0(root) gid=0(root) groups=0(root)
```

---

### 3. What is GID? How to define it?

**GID (Group Identifier)** is a unique numerical value assigned to a group of users in Linux.

Two types of GID exist:

1. **Primary GID**: Stored in the 4th field of `/etc/passwd`. Automatically assigned to all new files and directories created by the user.
2. **Supplementary/Secondary GIDs**: Listed in `/etc/group`. Grant additional group privileges (e.g., `wheel`, `audio`, `storage`).

**How to determine GID:**
Use `id -g` to print the primary GID, or `id -G` / `groups` to display all group memberships.

```bash
[tim@tims-dell ~]$ id -g
1000
[tim@tims-dell ~]$ id -G
1000 3 90 957 966 980 982 983 984 985 989 995 998
[tim@tims-dell ~]$ groups
tim sys network nopasswdlogin realtime rfkill users video uucp storage lp audio wheel
```

---

### 4. How to determine belonging of user to the specific group?

To verify user membership in a specific group:

1. Use `groups <username>`.
2. Use `id <username>`.
3. Use `getent group <groupname>`.
4. Search `/etc/group` using `grep`.

```bash
[tim@tims-dell ~]$ groups tim
tim : tim sys network wheel audio lp storage uucp video users rfkill realtime nopasswdlogin
[tim@tims-dell ~]$ getent group wheel
wheel:x:998:tim
[tim@tims-dell ~]$ grep "wheel" /etc/group
wheel:x:998:tim
```

---

### 5. What are the commands for adding a user to the system? What are the basic parameters required to create a user?

Primary commands for adding a user:

* `useradd` (low-level utility)
* `adduser` (interactive high-level script/wrapper)

**Basic parameters for `useradd`:**

* `-m`: Create the user's home directory (`/home/username`).
* `-s <shell>`: Specify default login shell (e.g., `/bin/bash`).
* `-g <group>`: Specify primary group.
* `-G <group1,group2>`: Specify secondary/supplementary groups (comma-separated).
* `-c "<comment>"`: Add GECOS info (full name or description).
* `-u <UID>`: Assign a specific custom UID.

```bash
[tim@tims-dell ~]$ sudo useradd -m -s /bin/bash -c "Lab Student" student
[sudo] password for tim: 
[tim@tims-dell ~]$ sudo passwd student
New password: 
Retype new password: 
passwd: password updated successfully
[tim@tims-dell ~]$ id student
uid=1001(student) gid=1001(student) groups=1001(student)
```

---

### 6. How do I change the name (account name) of an existing user?

To rename an existing user account, use `usermod` with the `-l` flag:
`sudo usermod -l <new_username> <old_username>`

To rename the user account, rename the home directory, and move its contents simultaneously, combine `-d` and `-m`:
`sudo usermod -d /home/<new_username> -m -l <new_username> <old_username>`

*Note:* The user must not have active running processes or open login sessions during the renaming process.

```bash
[tim@tims-dell ~]$ sudo usermod -d /home/student_lab -m -l student_lab student
[sudo] password for tim: 
[tim@tims-dell ~]$ id student_lab
uid=1001(student_lab) gid=1001(student) groups=1001(student)
[tim@tims-dell ~]$ ls -d /home/student_lab
/home/student_lab
```

---

### 7. What is skell_dir? What is its structure?

`skel_dir` (the `/etc/skel` directory) is a skeleton template directory. All files and directories inside `/etc/skel` are automatically copied to a new user's home directory when created using `useradd -m`.

**Structure of `/etc/skel`:**
Contains default user configuration files (dotfiles) used to initialize the user shell environment (`.bashrc`, `.bash_profile`, `.bash_logout`, `.config/`, etc.).

```bash
[tim@tims-dell ~]$ ls -la /etc/skel
total 16
drwxr-xr-x 1 root root   90 Sep 29 14:26 .
drwxr-xr-x 1 root root 4490 Oct 11 20:27 ..
-rw-r--r-- 1 root root   21 Sep 26 13:53 .bash_logout
-rw-r--r-- 1 root root   57 Sep 26 13:53 .bash_profile
-rw-r--r-- 1 root root  172 Sep 26 13:53 .bashrc
drwxr-xr-x 1 root root  394 Jul 17 22:13 .config
-rw-r--r-- 1 root root   56 Jan 16  2026 .zshrc
```

---

### 8. How to remove a user from the system (including his mailbox)?

To delete a user account, use the `userdel` command.

To remove the user **along with their home directory and mail spool file** (`/var/spool/mail/username`), include the `-r` flag:
`sudo userdel -r <username>`

```bash
[tim@tims-dell ~]$ sudo userdel -r student_lab
userdel: student_lab mail spool (/var/spool/mail/student_lab) not found
[tim@tims-dell ~]$ id student_lab
id: 'student_lab': no such user
```

---

### 9. What commands and keys should be used to lock and unlock a user account?

Account locking and unlocking are performed using `usermod` or `passwd`.

**Locking an account:**

* `sudo usermod -L <username>` or `sudo passwd -l <username>`
(Prepends an `!` character to the password hash in `/etc/shadow`, invalidating password login).
* Alternatively, disable login shell: `sudo usermod -s /usr/bin/nologin <username>`.

**Unlocking an account:**

* `sudo usermod -U <username>` or `sudo passwd -u <username>`
(Removes the `!` prefix from `/etc/shadow`).

```bash
[tim@tims-dell ~]$ sudo useradd -m testuser
[sudo] password for tim: 
[tim@tims-dell ~]$ sudo passwd testuser
New password: 
Retype new password: 
passwd: password updated successfully
[tim@tims-dell ~]$ sudo usermod -L testuser
[tim@tims-dell ~]$ sudo grep testuser /etc/shadow
testuser:!$y$j9T$qEbMfVAPa1AYwEXqieL51/$BuVqwGGYrDUjJwWkDmkcZjn/3/26HFBP7bV0JuGP3OA:20737::::::
```

---

### 10. How to remove a user's password and provide him with a password-free login for subsequent password change?

1. **Remove user password:**
Use the `-d` (delete password) flag with `passwd`:
`sudo passwd -d <username>`
2. **Force password change on next login:**
Use the `-e` (expire password) flag with `passwd` or run `sudo chage -d 0 <username>`.

Upon the next login attempt, the user enters without providing a current password but is immediately prompted to configure a new password.

```bash
[tim@tims-dell ~]$ sudo passwd -d testuser
passwd: password changed.
[tim@tims-dell ~]$ sudo passwd -e testuser
passwd: password changed.
[tim@tims-dell ~]$ sudo chage -l testuser
Last password change                                    : password must be changed
Password expires                                        : password must be changed
Password inactive                                       : password must be changed
Account expires                                         : never
Maximum number of days between password change          : -1
Number of days of warning before password expires       : -1
```

---

## Task 2: File Permissions and Access Control

### 11. Display the extended format of information about the directory, tell about the information columns displayed on the terminal.

To display detailed metadata for a directory entry itself (rather than listing its contents), use `ls -ld <path_to_directory>`.

```bash
[tim@tims-dell ~]$ ls -ld /etc
drwxr-xr-x 1 root root 4490 Oct 11 20:45 /etc
```

**Column Explanation:**

1. `drwxr-xr-x`: File type and permission string.
* `d`: File type indicator — directory.
* `rwx`: Owner (`root`) permissions — read, write, execute.
* `r-x`: Group (`root`) permissions — read, execute.
* `r-x`: Others permissions — read, execute.


2. `1`: Number of hard links pointing to this inode (for directories, includes subdirectories, `.`, and `..`).
3. `root`: User owner account.
4. `root`: Group owner account.
5. `4462`: Metadata size in bytes.
6. `Sep 25 17:30`: Timestamp of last modification.
7. `/etc`: Directory name.

---

### 12. What access rights exist and for whom (i. e., describe the main roles)? Briefly describe the acronym for access rights.

**Main Roles (Subject Categories):**

* **u (User / Owner)**: The user account that owns the file/directory.
* **g (Group)**: Accounts belonging to the file's assigned group owner.
* **o (Others)**: All other users on the system.
* **a (All)**: All three categories combined (`u + g + o`).

**Access Rights Acronyms (rwx):**

* **r (Read)**:
* *Files*: Permission to read file content.
* *Directories*: Permission to list contents inside the directory (e.g., `ls`).


* **w (Write)**:
* *Files*: Permission to modify or overwrite file content.
* *Directories*: Permission to create, delete, or rename files within the directory.


* **x (Execute)**:
* *Files*: Permission to execute the file as a program or script.
* *Directories*: Permission to enter the directory (e.g., `cd`) and access file metadata.



---

### 13. What is the sequence of defining the relationship between the file and the user?

When a user attempts an operation (read, write, execute) on a file, the Linux kernel checks permissions in the following strict order:

1. **User/Owner Check:**
If the user's UID matches the file owner UID, **Owner permissions (`u`)** are applied exclusively. Group and Others permissions are completely ignored.
2. **Group Check:**
If the user is not the owner, but belongs to the file's group owner, **Group permissions (`g`)** are applied exclusively. Others permissions are ignored.
3. **Others Check:**
If the user is neither the file owner nor a group member, **Others permissions (`o`)** are applied.

*Note:* The superuser `root` (UID 0) bypasses standard `r` and `w` restrictions regardless of file permission bits.

---

### 14. What commands are used to change the owner of a file (directory), as well as the mode of access to the file? Give examples, demonstrate on the terminal.

* `chown` (Change Owner): Changes user and/or group ownership of a file/directory.
* `chgrp` (Change Group): Changes group ownership only.
* `chmod` (Change Mode): Changes access mode permissions (`rwx`).

```bash
[tim@tims-dell ~]$ touch demo_file.txt
ls -l demo_file.txt
-rw-r--r-- 1 tim tim 0 Oct 11 20:54 demo_file.txt
[tim@tims-dell ~]$ chmod 750 demo_file.txt
ls -l demo_file.txt
-rwxr-x--- 1 tim tim 0 Oct 11 20:54 demo_file.txt
[tim@tims-dell ~]$ sudo chown testuser:testuser demo_file.txt
ls -l demo_file.txt
[sudo] password for tim: 
-rwxr-x--- 1 testuser testuser 0 Oct 11 20:54 demo_file.txt
[tim@tims-dell ~]$ sudo chown tim:tim demo_file.txt
rm demo_file.txt
```

---

### 15. What is an example of octal representation of access rights? Describe the umask command.

**Octal (Numeric) Permission Representation:**
Permissions are derived by summing binary bit values:

* `r` (read) = 4
* `w` (write) = 2
* `x` (execute) = 1
* `-` (no permission) = 0

Examples:

* `7` = 4 + 2 + 1 = `rwx`
* `6` = 4 + 2 + 0 = `rw-`
* `5` = 4 + 0 + 1 = `r-x`
* `4` = 4 + 0 + 0 = `r--`

Mode `755` represents `rwxr-xr-x` (owner — `rwx`, group — `r-x`, others — `r-x`), while `644` represents `rw-r--r--`.

**The `umask` Command (User Mask):**
`umask` defines the default mask applied when creating new files and directories.
Base permissions before mask application:

* Files: `666` (`rw-rw-rw-`)
* Directories: `777` (`rwxrwxrwx`)

Formula for new object permissions: **Base Permissions MINUS umask**.
With `umask 022`:

* New file: `666 - 022 = 644` (`rw-r--r--`)
* New directory: `777 - 022 = 755` (`rwxrwxrwx`)

```bash
[tim@tims-dell ~]$ umask
0022
[tim@tims-dell ~]$ umask -S
u=rwx,g=rx,o=rx
```

---

### 16. Give definitions of sticky bits and mechanism of identifier substitution. Give an example of files and directories with these attributes.

1. **Sticky Bit (`t` / octal `1000`):**
* **Definition**: A special attribute applied to directories. When set, files within the directory can only be deleted or renamed by the file owner, directory owner, or `root`.
* **Example**: Temporary directories `/tmp` and `/var/tmp` (permissions `drwxrwxrwt`).

2. **SUID (Set User ID, `s` / octal `4000`):**
* **Definition**: Process identifier substitution mechanism. When an executable with SUID is run, the resulting process executes with the privileges of the **file owner**, rather than the user executing it.
* **Example**: `/usr/bin/passwd` binary (`-rwsr-xr-x`). Allows regular users to update their password hash inside `/etc/shadow` (owned by `root`).

3. **SGID (Set Group ID, `s` / octal `2000`):**
* **Definition**: On executable files, functions like SUID for group rights. On directories, newly created files automatically inherit the directory's group owner.

```bash
[tim@tims-dell ~]$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 88984 Jul 31 21:01 /usr/bin/passwd
[tim@tims-dell ~]$ ls -ld /tmp
drwxrwxrwt 20 root root 560 Oct 11 20:54 /tmp
```

---

### 17. What file attributes should be present in the command script?

To ensure a shell script executes properly in Linux, the following mandatory attributes and requirements must be present:

1. **Execute Permission (`+x` / Executable bit):**
The file must have execution permission enabled (`chmod +x script.sh` or octal mode `755` / `700`).
2. **Read Permission (`+r` / Read bit):**
The shell interpreter must have permission to read the script contents.
3. **Regular File Type (`-`):**
The target must be a standard text file.
4. **Shebang Header (`#!`):**
The first line of the script must contain a Shebang line specifying the absolute path to the interpreter (e.g., `#!/bin/bash` or `#!/usr/bin/env bash`).

```bash
[tim@tims-dell ~]$ echo '#!/bin/bash' > test_script.sh
echo 'echo "Hello from script"' >> test_script.sh
[tim@tims-dell ~]$ chmod +x test_script.sh
[tim@tims-dell ~]$ ls -l test_script.sh
-rwxr-xr-x 1 tim tim 37 Oct 11 21:00 test_script.sh
[tim@tims-dell ~]$ ./test_script.sh
Hello from script
[tim@tims-dell ~]$ rm test_script.sh
```
