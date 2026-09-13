# Report on LAB 1

## Tasks

### 1. Log in to the system as root.
Open your terminal application.Type
`sudo -i` or `sudo su -` or `su -` and enter your own user password to simulate a root login shell. Alternatively, type `su -` and enter the root password directly (if the root account is enabled). Type `exit` or press Ctrl-D to leave the root session.

```bash
[tim@tims-dell ~]$ sudo -i
[sudo] password for tim: 
[root@tims-dell ~]#
```

### 2. Use the passwd command to change the password. Examine the basic parameters of the command. What system file does it change*?
The passwd command primarily updates the encrypted password hash and aging information in the `/etc/shadow` file.

```bash
[root@tims-dell ~]# passwd
New password: 
Retype new password: 
passwd: password updated successfully
```

### 3. Determine the users registered in the system, as well as what commands they execute. What additional information can be gleaned from the command execution?
Find Registered Users: View the /etc/passwd file (e.g., using `cat /etc/passwd`). Every local user account has a dedicated line in this file.
See Currently Running Commands: Use tools like `w`, `who`, `top`, or `ps -aux`. The `w` command is especially helpful because it shows who is logged in and what command they are running at that exact moment in the WHAT column.
See Past Executed Commands: Check the user's shell history file (like `~/.bash_history`) or look at system-wide audit logs if accounting tools like `psacct` or `auditd` are enabled.

- User Intent and Role: You can figure out if the user is a developer, a system administrator, or a regular office worker based on the tools they use (e.g., running `gcc` vs. `git` vs. `libreoffice`).
- Security Risks & Malicious Activity: You can spot unauthorized attempts to gain root privileges (e.g., frequent, failed sudo attempts) or dangerous behaviors (e.g., running `rm -rf` / or downloading unknown scripts with curl).
- System Resource Impact: You can see how much CPU, memory, and I/O load a specific user's commands are placing on the server.
  For me personally it was essential during a set up my laptop for audio production and low latency sound processing. I used `pw-top`, `b-top`, and `htop` to monitor system resources and troubleshooting cpu workloads. I did also changing the grub/limine boot config to isolate the cpu cores(`isolcpus=`, `nohz_full` and so on).
- Working Hours & Habits: Timestamped command logs reveal exactly when a user is most active, helping establish a baseline for normal behavior.
- System Troubleshooting Context: If a system crashes, looking at the last executed commands reveals exactly what action caused the failure.

```bash
root@tims-dell ~]# cat /etc/password
cat: /etc/password: No such file or directory
[root@tims-dell ~]# cat /etc/passwd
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
systemd-network:x:977:977:systemd Network Management:/:/usr/bin/nologin
systemd-oom:x:976:976:systemd Userspace OOM Killer:/:/usr/bin/nologin
systemd-journal-remote:x:975:975:systemd Journal Remote:/:/usr/bin/nologin
systemd-resolve:x:974:974:systemd Resolver:/:/usr/bin/nologin
systemd-timesync:x:973:973:systemd Time Synchronization:/:/usr/bin/nologin
tss:x:972:972:tss user for tpm2:/:/usr/bin/nologin
uuidd:x:971:971:UUID generator helper daemon:/var/lib/libuuid:/usr/bin/nologin
alpm:x:970:970:Arch Linux Package Management:/:/usr/bin/nologin
avahi:x:969:969:Avahi mDNS/DNS-SD daemon:/:/usr/bin/nologin
_talkd:x:968:968:User for legacy talkd server:/:/usr/bin/nologin
polkitd:x:102:102:User for polkitd:/:/usr/bin/nologin
nvidia-persistenced:x:143:143:NVIDIA Persistence Daemon:/:/usr/bin/nologin
named:x:40:40:BIND DNS Server:/:/usr/bin/nologin
dnsmasq:x:965:965:dnsmasq daemon:/:/usr/bin/nologin
fwupd:x:964:964:Firmware update daemon:/var/lib/fwupd:/usr/bin/nologin
git:x:963:963:git daemon user:/:/usr/bin/git-shell
nm-openvpn:x:962:962:NetworkManager OpenVPN:/var/lib/openvpn/chroot:/usr/bin/nologin
openvpn:x:961:961:OpenVPN:/:/usr/bin/nologin
passim:x:960:960:Local Caching Server:/usr/share/empty:/usr/bin/nologin
pcscd:x:959:959:PC/SC Smart Card Daemon:/:/usr/bin/nologin
plasmalogin:x:958:958:PLASMALOGIN Greeter Account:/var/lib/plasmalogin:/usr/bin/nologin
rpc:x:32:32:Rpcbind Daemon:/var/lib/rpcbind:/usr/bin/nologin
rpcuser:x:34:34:RPC Service User:/var/lib/nfs:/usr/bin/nologin
tim:x:1000:1000:Timothy:/home/tim:/bin/fish
sddm:x:956:956:SDDM Greeter Account:/var/lib/sddm:/usr/bin/nologin
rtkit:x:955:955:RealtimeKit:/:/usr/bin/nologin
brltty:x:952:952:Braille Device Daemon:/var/lib/brltty:/usr/bin/nologin
qemu:x:951:951:QEMU user:/:/usr/bin/nologin
[root@tims-dell ~]# chfn
Changing finger information for root.
Name []: 
Office []: 
Office Phone []: 
Home Phone []: 


Finger information not changed.
[root@tims-dell ~]# finger tim
-bash: finger: command not found
[root@tims-dell ~]# pacman -S finger
error: target not found: finger
[root@tims-dell ~]# grep tim /etc/passwd
systemd-timesync:x:973:973:systemd Time Synchronization:/:/usr/bin/nologin
tim:x:1000:1000:Timothy:/home/tim:/bin/fish
rtkit:x:955:955:RealtimeKit:/:/usr/bin/nologin
```

### 4. Change personal information about yourself.
to change information about yourself(regular user) or any other user's information(root user/administrator) use the `chfn` command.
If you want to change specific fields instantly in a single line, use flags: `-f`: Full Name `-o`: Office Number `-w`: Work Phone `-h`: Home Phone.

For root: `chfn username`; `chfn -f <full_name> -o <office_number> -w <work_phone> -h <home_phone> username`.

```bash
[root@tims-dell ~]# chfn -r "3" tim
Try 'chfn --help' for more information.
[root@tims-dell ~]# chfn --help

Usage:
 chfn [options] [<username>|<UID>]

Change your finger information.

Options:
 -f, --full-name <full-name>  real name
 -o, --office <office>        office number
 -p, --office-phone <phone>   office phone number
 -h, --home-phone <phone>     home phone number

 -u, --help                   display this help
 -V, --version                display version

For more details see chfn(1).
[root@tims-dell ~]# chfn -o "3" tim
Changing finger information for tim.

Finger information changed.
[root@tims-dell ~]# chfn -o "" tim
Changing finger information for tim.

Finger information changed.
```

### 5. Become familiar with the Linux help system and the `man` and `info` commands. Get help on the previously discussed commands, define and describe any two keys for these commands. Give examples.
You can access the comprehensive manuals for any of our previously discussed commands by typing: `man passwd` or `info passwd`; `man chfn` or `info chfn`; `man usermod` or `info usermod`.
```
SYNOPSIS (how to use in the command line)
     passwd [options] [LOGIN]
```
```
OPTIONS (The options which apply to the following command)

(for chfn)
  -u, --unlock
         Unlock  the  password  of the named account.
         This option re-enables a password by changing the password back to
         its previous value (to the value before using the -l option).
```

### 6. Explore the `more` and `less` commands using the help system. View the contents of files `.bash*` using commands.
Both more and less are terminal utilities called "pagers," designed to let you view the contents of a text file one screenful at a time. The modern Linux proverb captures their primary difference perfectly: "less is more, but more advanced."

### 7. * Describe in plans that you are working on laboratory work 1. Tip: You should read the documentation for the finger command.
The finger command reads a hidden file named '.plan' in your user home directory to display what project or task you are working on.
On Arch Linux(my system), the finger package is not available in the official core repositories.

#### Use the Built-in Alternative (pinky)
Arch Linux includes pinky by default as part of the standard coreutils package. It behaves almost identically to finger and reads the exact same .plan file from your home directory.
- Create your plan file: `nano ~/.plan` (false: i needed to write "/home/$USER/.plan" instead of "~/.plan", because in first situation it saved the file in the current directory, not in the user's home directory)
- Write your lab text inside, save, and exit.
- Run `pinky -l $USER` to print your plan.

```bash
[root@tims-dell ~]# man finger
man: can't set the locale; make sure $LC_* and $LANG are correct
No manual entry for finger
[root@tims-dell ~]# info finger
info: No menu item 'finger' in node '(dir)Top'
[root@tims-dell ~]# nano ~/.plan
[root@tims-dell ~]# pinky -l tim
Login name: tim                         In real life:  Timothy
Directory: /home/tim                    Shell:  /bin/fish

[root@tims-dell ~]# nano /home/tim/.plan
[root@tims-dell ~]# pinky -l tim
Login name: tim                         In real life:  Timothy
Directory: /home/tim                    Shell:  /bin/fish
Plan:
I'm working on a lab 1 from the subject Operation Systems.

[root@tims-dell ~]# 
```

### 8. * List the contents of the home directory using the ls command, define its files and directories. Hint: Use the help system to familiarize yourself with the ls command.

```bash
[root@tims-dell ~]# ls /home/tim/
'Audio Assault'   Desktop   Documents   Downloads   Pictures   RPR   Screencasts  'Surge XT'   perf.data   repos   tracing_on
[root@tims-dell ~]# info ls

[root@tims-dell ~]# ls -a /home/tim/
 .               .bashrc   .drumgizmo   .npm              .profile    .ssh     .wget-hsts       Documents    'Surge XT'
 ..              .cache    .gnupg       .nv               .rustup     .var     .zshenv          Downloads     perf.data
 .bash_history   .cargo    .gtkrc-2.0   .password-store   .si_apack   .vital   .zshrc           Pictures      repos
 .bash_logout    .config   .icons       .pki              .sigstore   .vst3   'Audio Assault'   RPR           tracing_on
 .bash_profile   .docker   .local       .plan             .silabs     .w3m     Desktop          Screencasts
[root@tims-dell ~]# 
```
#### Configuration & Environment Files (Dotfiles)
- .bash_history: Stores the history of commands I have typed in the Bash shell.
- .bash_logout: Holds instructions to execute when I log out of a Bash session.
- .bash_profile / .profile: Shell scripts that run once when I log into my system to set up my initial environment.
- .bashrc / .zshrc: Run-control files that configure shell settings, aliases, and prompts every time I open a new Bash or Zsh terminal.
- .zshenv: Configures global environment variables for the Zsh shell.
- .gtkrc-2.0: Legacy configuration file for styling GTK 2 user interfaces.
- .plan: The text file I created for my lab task; read by finger or pinky to show my active projects.
#### System & Cache Directories
- .cache/: Temporary data and caches generated by applications to improve performance.
- .config/: The modern location where most Linux applications store their user-specific configurations (XDG Base Directory standard).
  - I did use this directory for setting up a Zed Code Editor, Pipewire audio server, etc.
- .local/: Contains user-specific applications, data libraries, and binaries (e.g., local python packages or custom desktop entries).
  - I did use this directory for setting up custom desktop entry for Cockos REAPER (needed a custom cursor sepifically for REAPER's custom UI).
- .pki/: Used by Chromium/Firefox engines to manage security certificates and keys.
- .var/: Typically managed by Flatpak to hold data and configurations for sandboxed applications. 
  - I do not use tis direktory, as I do not use Flatpak. Maybe i should do some trashing.

#### Security & Developer Tools
- .cargo/ / .rustup/: Form the runtime, package repository, and manager for the Rust programming language.
  - Use this to learn Rust audio programming.
- .docker/: Holds configuration details and authentication credentials for Docker containers.
- .gnupg/: Stores keys and configurations for GnuPG (GPG) encryption and signing.
- .npm/: Cache directory for the Node.js package manager.
- .password-store/: Data directory for pass, the standard Unix password manager.
- .sigstore/: Configuration for verifying software supply chain signatures.
- .ssh/: Stores your secure shell cryptographic keys, known hosts, and SSH connections.
- repos/: A standard developer folder used to house Git repositories and source code projects.
  - This is where I store my repositories.
