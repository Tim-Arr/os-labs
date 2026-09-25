# Report on LAB 1

## Task 1

### 1. Log in to the system as root.
Open your terminal application.Type
`sudo -i` or `sudo su -` or `su -` and enter your own user password to simulate a root login shell. Alternatively, type `su -` and enter the root password directly (if the root account is enabled). Type `exit` or press Ctrl-D to leave the root session.

```bash
[tim@tims-dell ~]$ sudo -i
[sudo] password for tim: 
[root@tims-dell ~]#
```

- - -
### 2. Use the passwd command to change the password. Examine the basic parameters of the command. What system file does it change*?
The passwd command primarily updates the encrypted password hash and aging information in the `/etc/shadow` file.

```bash
[root@tims-dell ~]# passwd
New password: 
Retype new password: 
passwd: password updated successfully
```

- - -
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

- - -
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

- - -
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

- - -
### 6. Explore the `more` and `less` commands using the help system. View the contents of files `.bash*` using commands.
Both more and less are terminal utilities called "pagers," designed to let you view the contents of a text file one screenful at a time. The modern Linux proverb captures their primary difference perfectly: "less is more, but more advanced."

- - -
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

- - -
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

- - -
## Task 2

### 1. Examine the tree command. Master the technique of applying a template, for example, display all files that contain a character 'c', or files that contain a specific sequence of characters. List subdirectories of the root directory up to and including the second nesting level.
The 'tree' command displays the structure of directories and files in a visual, tree-like format directly in your terminal.
```bash
[tim@tims-dell repos]$ cd /home/tim/RPR/Media/Projects/
[tim@tims-dell Projects]$ tree
.
├── concert
│   ├── AutoSaves
│   │   ├── concert-2026-08-07_1812.rpp-bak
│   │   ├── concert-2026-08-07_1822.rpp-bak
│   │   ├── concert-2026-08-07_1832.rpp-bak
│   │   ├── concert-2026-08-07_1842.rpp-bak
│   │   ├── concert-2026-08-07_1852.rpp-bak
│   │   ├── concert-2026-08-07_1902.rpp-bak
│   │   ├── concert-2026-08-07_1912.rpp-bak
│   │   └── concert-2026-08-07_2002.rpp-bak
│   ├── Backups
│   │   ├── concert-2026-08-04_185456.rpp-bak
│   │   └── concert-2026-08-05_150929.rpp-bak
│   ├── concert.RPP
│   ├── concert.RPP-UNDO
│   └── Media
│       ├── concert 08.08.26.wav
│       └── peaks
│           └── concert 08.08.26.wav.reapeaks
├── DRM
│   ├── Aasimonster-template.rpp
│   ├── AutoSaves
│   │   ├── crocell-2026-09-25_1707.rpp-bak
│   │   ├── crocell-2026-09-25_1717.rpp-bak
│   │   ├── muldjord-2026-08-04_0110.rpp-bak
│   │   ├── muldjord-2026-08-04_0230.rpp-bak
│   │   ├── muldjord-2026-08-24_1636.rpp-bak
│   │   ├── muldjord-2026-08-24_1646.rpp-bak
│   │   ├── muldjord-2026-08-24_1716.rpp-bak
│   │   ├── muldjord-2026-08-27_1209.rpp-bak
│   │   ├── muldjord-2026-08-27_1219.rpp-bak
│   │   ├── muldjord-2026-08-27_1719.rpp-bak
│   │   ├── muldjord-2026-08-27_1729.rpp-bak
│   │   ├── muldjord-2026-08-27_1739.rpp-bak
│   │   ├── muldjord-2026-08-27_1759.rpp-bak
│   │   ├── muldjord-2026-08-27_2114.rpp-bak
│   │   ├── muldjord-2026-08-27_2124.rpp-bak
│   │   ├── muldjord-2026-08-28_1212.rpp-bak
│   │   ├── muldjord-2026-08-28_2152.rpp-bak
│   │   ├── muldjord-2026-08-28_2202.rpp-bak
│   │   ├── muldjord-2026-08-28_2212.rpp-bak
│   │   ├── muldjord-2026-08-31_1454.rpp-bak
│   │   ├── muldjord-2026-08-31_1714.rpp-bak
│   │   ├── muldjord-2026-08-31_1724.rpp-bak
│   │   ├── muldjord-2026-08-31_1739.rpp-bak
│   │   ├── muldjord-2026-09-01_1910.rpp-bak
│   │   ├── muldjord-2026-09-01_1920.rpp-bak
│   │   ├── muldjord-2026-09-01_1940.rpp-bak
│   │   ├── muldjord-2026-09-01_1950.rpp-bak
│   │   ├── muldjord-2026-09-01_2010.rpp-bak
│   │   ├── muldjord-2026-09-01_2020.rpp-bak
│   │   ├── muldjord-2026-09-01_2031.rpp-bak
│   │   ├── muldjord-2026-09-01_2041.rpp-bak
│   │   ├── muldjord-2026-09-01_2101.rpp-bak
│   │   ├── muldjord-2026-09-01_2111.rpp-bak
│   │   ├── muldjord-2026-09-01_2121.rpp-bak
│   │   ├── muldjord-2026-09-01_2131.rpp-bak
│   │   ├── muldjord-2026-09-01_2141.rpp-bak
│   │   ├── muldjord-2026-09-02_2352.rpp-bak
│   │   ├── muldjord-2026-09-03_0033.rpp-bak
│   │   ├── muldjord-2026-09-03_0044.rpp-bak
│   │   ├── muldjord-2026-09-03_1326.rpp-bak
│   │   ├── muldjord-2026-09-03_1336.rpp-bak
│   │   ├── muldjord-2026-09-03_1406.rpp-bak
│   │   ├── muldjord-2026-09-04_1114.rpp-bak
│   │   ├── muldjord-2026-09-04_1235.rpp-bak
│   │   ├── muldjord-2026-09-19_2047.rpp-bak
│   │   ├── muldjord-2026-09-19_2057.rpp-bak
│   │   ├── muldjord-2026-09-19_2357.rpp-bak
│   │   ├── muldjord-2026-09-20_0007.rpp-bak
│   │   ├── muldjord-2026-09-20_0027.rpp-bak
│   │   ├── muldjord-2026-09-20_0045.rpp-bak
│   │   ├── muldjord-2026-09-20_0055.rpp-bak
│   │   └── muldjord-2026-09-20_0105.rpp-bak
│   ├── AVD.RPP
│   ├── AVD.RPP-UNDO
│   ├── Backups
│   │   ├── crocell-2026-07-28_163040.rpp-bak
│   │   ├── muldjord-2026-07-25_000852.rpp-bak
│   │   ├── muldjord-2026-07-26_191817.rpp-bak
│   │   ├── muldjord-2026-07-27_185755.rpp-bak
│   │   ├── muldjord-2026-07-28_012030.rpp-bak
│   │   ├── muldjord-2026-08-04_024013.rpp-bak
│   │   ├── muldjord-2026-08-27_123825.rpp-bak
│   │   ├── muldjord-2026-08-27_165749.rpp-bak
│   │   ├── muldjord-2026-08-27_202028.rpp-bak
│   │   ├── muldjord-2026-08-27_212604.rpp-bak
│   │   ├── muldjord-2026-08-28_125835.rpp-bak
│   │   ├── muldjord-2026-08-31_172908.rpp-bak
│   │   ├── muldjord-2026-09-01_185924.rpp-bak
│   │   ├── muldjord-2026-09-01_220040.rpp-bak
│   │   ├── muldjord-2026-09-02_174300.rpp-bak
│   │   └── muldjord-2026-09-20_181541.rpp-bak
│   ├── CrocellKit-Reaper_template.rpp
│   ├── crocell.RPP
│   ├── crocell.RPP-UNDO
│   ├── DRSKit-Reaper_template.rpp
│   ├── Media
│   │   ├── 16-260726_1846.wav
│   │   ├── 16-260726_1855.wav
│   │   ├── 16-260726_1856.wav
│   │   ├── 17-260804_0232.wav
│   │   ├── 18-260804_0232.wav
│   │   ├── 19-260804_0235-01.wav
│   │   ├── 19-260804_0235-02.wav
│   │   ├── 19-260804_0235-03.wav
│   │   ├── 19-260804_0235-04.wav
│   │   ├── 19-260804_0235.wav
│   │   ├── 19-260804_0236.wav
│   │   ├── 21-L In-260901_2058.wav
│   │   ├── 21-L In-260901_2059-01.wav
│   │   ├── 21-L In-260901_2059-02.wav
│   │   ├── 21-L In-260901_2059.wav
│   │   ├── 22-R In-260901_2058.wav
│   │   ├── 22-R In-260901_2059-01.wav
│   │   ├── 22-R In-260901_2059-02.wav
│   │   ├── 22-R In-260901_2059.wav
│   │   ├── 23-260901_2102.wav
│   │   ├── 23-260901_2103-01.wav
│   │   ├── 23-260901_2103-02.wav
│   │   ├── 23-260901_2103-03.wav
│   │   ├── 23-260901_2103-04.wav
│   │   ├── 23-260901_2103.wav
│   │   ├── 23-260901_2104-01.wav
│   │   ├── 23-260901_2104-02.wav
│   │   ├── 23-260901_2104.wav
│   │   ├── 23-260901_2108.wav
│   │   ├── 23-260901_2109-01.wav
│   │   ├── 23-260901_2109-02.wav
│   │   ├── 23-260901_2109.wav
│   │   ├── 23-260901_2110-01.wav
│   │   ├── 23-260901_2110-02.wav
│   │   ├── 23-260901_2110-03.wav
│   │   ├── 23-260901_2110-04.wav
│   │   ├── 23-260901_2110.wav
│   │   ├── 23-260901_2119-01.wav
│   │   ├── 23-260901_2119-02.wav
│   │   ├── 23-260901_2119.wav
│   │   ├── 23-260901_2120-01.wav
│   │   ├── 23-260901_2120-02.wav
│   │   ├── 23-260901_2120-03.wav
│   │   ├── 23-260901_2120-04.wav
│   │   ├── 23-260901_2120-05.wav
│   │   ├── 23-260901_2120.wav
│   │   ├── 23-260901_2121-01.wav
│   │   ├── 23-260901_2121-02.wav
│   │   ├── 23-260901_2121.wav
│   │   ├── 23-260901_2123-01.wav
│   │   ├── 23-260901_2123-02.wav
│   │   ├── 23-260901_2123.wav
│   │   ├── 23-260901_2124-01.wav
│   │   ├── 23-260901_2124-02.wav
│   │   ├── 23-260901_2124.wav
│   │   ├── 23-260901_2125-01.wav
│   │   ├── 23-260901_2125-02.wav
│   │   ├── 23-260901_2125.wav
│   │   ├── 23-260901_2126-01.wav
│   │   ├── 23-260901_2126-02.wav
│   │   ├── 23-260901_2126-03.wav
│   │   ├── 23-260901_2126-04.wav
│   │   ├── 23-260901_2126.wav
│   │   ├── 23-260901_2127.wav
│   │   ├── 26-260901_2128-01.wav
│   │   ├── 26-260901_2128-02.wav
│   │   ├── 26-260901_2128.wav
│   │   ├── 26-260901_2129.wav
│   │   ├── 26-260901_2130.wav
│   │   ├── impulses
│   │   │   └── IR SM57 V30 4 Raw.wav
│   │   └── peaks
│   │       ├── 16-260726_1846.wav.reapeaks
│   │       ├── 16-260726_1855.wav.reapeaks
│   │       ├── 16-260726_1856.wav.reapeaks
│   │       ├── 17-260804_0232.wav.reapeaks
│   │       ├── 18-260804_0232.wav.reapeaks
│   │       ├── 19-260804_0235-01.wav.reapeaks
│   │       ├── 19-260804_0235-02.wav.reapeaks
│   │       ├── 19-260804_0235-03.wav.reapeaks
│   │       ├── 19-260804_0235-04.wav.reapeaks
│   │       ├── 19-260804_0235.wav.reapeaks
│   │       ├── 19-260804_0236.wav.reapeaks
│   │       ├── 21-L In-260901_2058.wav.reapeaks
│   │       ├── 21-L In-260901_2059-01.wav.reapeaks
│   │       ├── 21-L In-260901_2059-02.wav.reapeaks
│   │       ├── 21-L In-260901_2059.wav.reapeaks
│   │       ├── 22-R In-260901_2058.wav.reapeaks
│   │       ├── 22-R In-260901_2059-01.wav.reapeaks
│   │       ├── 22-R In-260901_2059-02.wav.reapeaks
│   │       ├── 22-R In-260901_2059.wav.reapeaks
│   │       ├── 23-260901_2102.wav.reapeaks
│   │       ├── 23-260901_2103-01.wav.reapeaks
│   │       ├── 23-260901_2103-02.wav.reapeaks
│   │       ├── 23-260901_2103-03.wav.reapeaks
│   │       ├── 23-260901_2103-04.wav.reapeaks
│   │       ├── 23-260901_2103.wav.reapeaks
│   │       ├── 23-260901_2104-01.wav.reapeaks
│   │       ├── 23-260901_2104-02.wav.reapeaks
│   │       ├── 23-260901_2104.wav.reapeaks
│   │       ├── 23-260901_2108.wav.reapeaks
│   │       ├── 23-260901_2109-01.wav.reapeaks
│   │       ├── 23-260901_2109-02.wav.reapeaks
│   │       ├── 23-260901_2109.wav.reapeaks
│   │       ├── 23-260901_2110-01.wav.reapeaks
│   │       ├── 23-260901_2110-02.wav.reapeaks
│   │       ├── 23-260901_2110-03.wav.reapeaks
│   │       ├── 23-260901_2110-04.wav.reapeaks
│   │       ├── 23-260901_2110.wav.reapeaks
│   │       ├── 23-260901_2119-01.wav.reapeaks
│   │       ├── 23-260901_2119-02.wav.reapeaks
│   │       ├── 23-260901_2119.wav.reapeaks
│   │       ├── 23-260901_2120-01.wav.reapeaks
│   │       ├── 23-260901_2120-02.wav.reapeaks
│   │       ├── 23-260901_2120-03.wav.reapeaks
│   │       ├── 23-260901_2120-04.wav.reapeaks
│   │       ├── 23-260901_2120-05.wav.reapeaks
│   │       ├── 23-260901_2120.wav.reapeaks
│   │       ├── 23-260901_2121-01.wav.reapeaks
│   │       ├── 23-260901_2121-02.wav.reapeaks
│   │       ├── 23-260901_2121.wav.reapeaks
│   │       ├── 23-260901_2123-01.wav.reapeaks
│   │       ├── 23-260901_2123-02.wav.reapeaks
│   │       ├── 23-260901_2123.wav.reapeaks
│   │       ├── 23-260901_2124-01.wav.reapeaks
│   │       ├── 23-260901_2124-02.wav.reapeaks
│   │       ├── 23-260901_2124.wav.reapeaks
│   │       ├── 23-260901_2125-01.wav.reapeaks
│   │       ├── 23-260901_2125-02.wav.reapeaks
│   │       ├── 23-260901_2125.wav.reapeaks
│   │       ├── 23-260901_2126-01.wav.reapeaks
│   │       ├── 23-260901_2126-02.wav.reapeaks
│   │       ├── 23-260901_2126-03.wav.reapeaks
│   │       ├── 23-260901_2126-04.wav.reapeaks
│   │       ├── 23-260901_2126.wav.reapeaks
│   │       ├── 23-260901_2127.wav.reapeaks
│   │       ├── 26-260901_2128-01.wav.reapeaks
│   │       ├── 26-260901_2128-02.wav.reapeaks
│   │       ├── 26-260901_2128.wav.reapeaks
│   │       ├── 26-260901_2129.wav.reapeaks
│   │       └── 26-260901_2130.wav.reapeaks
│   ├── muldjord.RPP
│   └── muldjord.RPP-UNDO
├── Media
├── Open the stars
│   ├── AutoSaves
│   │   └── Open the stars-2026-07-27_1820.rpp-bak
│   ├── Backups
│   │   ├── Open the stars-2026-07-27_171114.rpp-bak
│   │   ├── Open the stars-2026-07-27_171303.rpp-bak
│   │   └── Open the stars-2026-07-27_183323.rpp-bak
│   ├── Media
│   │   ├── 13-260727_1503.wav
│   │   ├── 14-260727_1530-03.wav
│   │   ├── 14-260727_1531.wav
│   │   ├── 18-260727_1703.wav
│   │   ├── 21-260727_1658.wav
│   │   └── peaks
│   │       ├── 13-260727_1503.wav.reapeaks
│   │       ├── 14-260727_1530-03.wav.reapeaks
│   │       ├── 14-260727_1531.wav.reapeaks
│   │       ├── 18-260727_1703.wav.reapeaks
│   │       └── 21-260727_1658.wav.reapeaks
│   ├── Open the stars.RPP
│   ├── Open the stars.RPP-UNDO
│   └── Render
│       ├── First linux pricol open the stars.mp3
│       └── open the stars minus.mp3
├── Prokyns u sviti
│   ├── AutoSaves
│   │   ├── Prokyns u sviti-2026-09-19_1921.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1233.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1342.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1352.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1402.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1412.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1422.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1442.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1503.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1514.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1524.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1534.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1544.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1554.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1634.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_1720.rpp-bak
│   │   └── Prokyns u sviti-2026-09-20_1800.rpp-bak
│   ├── Backups
│   │   ├── Prokyns u sviti-2026-09-19_191426.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-19_195206.rpp-bak
│   │   ├── Prokyns u sviti-2026-09-20_132226.rpp-bak
│   │   └── Prokyns u sviti-2026-09-20_170336.rpp-bak
│   ├── Media
│   │   ├── 01-260919_1315-01.wav
│   │   ├── 01-260919_1321.wav
│   │   ├── 01-260919_1325-02.wav
│   │   ├── 01-260919_1326.wav
│   │   ├── 01-260919_1327.wav
│   │   ├── 01-260919_1343.wav
│   │   ├── 01-260919_1344.wav
│   │   ├── 01-260919_1347.wav
│   │   ├── 01-260919_1840-02-glued.wav
│   │   ├── 01-260919_1840-02.wav
│   │   ├── 01-260919_1841-02.wav
│   │   ├── 01-260919_1843-02.wav
│   │   ├── 01-260919_1849-02.wav
│   │   ├── 01-260919_1851-02.wav
│   │   ├── 02-bass-260919_1909.wav
│   │   ├── 02-bass-260919_1910-02.wav
│   │   ├── 02-bass-260919_1912-01.wav
│   │   ├── 06-260920_1409.wav
│   │   ├── 06-260920_1410.wav
│   │   ├── 06-260920_1414.wav
│   │   ├── 06-260920_1453.wav
│   │   ├── 06-260920_1454.wav
│   │   ├── 06-260920_1455-01.wav
│   │   ├── 06-260920_1455.wav
│   │   ├── 06-260920_1456.wav
│   │   ├── 06-260920_1457.wav
│   │   ├── 06-260920_1501-01.wav
│   │   ├── 06-260920_1501.wav
│   │   ├── 06-260920_1502.wav
│   │   ├── 06-260920_1513.wav
│   │   ├── 06-260920_1514.wav
│   │   └── peaks
│   │       ├── 01-260919_1315-01.wav.reapeaks
│   │       ├── 01-260919_1321.wav.reapeaks
│   │       ├── 01-260919_1325-02.wav.reapeaks
│   │       ├── 01-260919_1326.wav.reapeaks
│   │       ├── 01-260919_1327.wav.reapeaks
│   │       ├── 01-260919_1343.wav.reapeaks
│   │       ├── 01-260919_1344.wav.reapeaks
│   │       ├── 01-260919_1347.wav.reapeaks
│   │       ├── 01-260919_1840-02-glued.wav.reapeaks
│   │       ├── 01-260919_1840-02.wav.reapeaks
│   │       ├── 01-260919_1841-02.wav.reapeaks
│   │       ├── 01-260919_1843-02.wav.reapeaks
│   │       ├── 01-260919_1849-02.wav.reapeaks
│   │       ├── 01-260919_1851-02.wav.reapeaks
│   │       ├── 02-bass-260919_1909.wav.reapeaks
│   │       ├── 02-bass-260919_1910-02.wav.reapeaks
│   │       ├── 02-bass-260919_1912-01.wav.reapeaks
│   │       ├── 06-260920_1409.wav.reapeaks
│   │       ├── 06-260920_1410.wav.reapeaks
│   │       ├── 06-260920_1414.wav.reapeaks
│   │       ├── 06-260920_1453.wav.reapeaks
│   │       ├── 06-260920_1454.wav.reapeaks
│   │       ├── 06-260920_1455-01.wav.reapeaks
│   │       ├── 06-260920_1455.wav.reapeaks
│   │       ├── 06-260920_1456.wav.reapeaks
│   │       ├── 06-260920_1457.wav.reapeaks
│   │       ├── 06-260920_1501-01.wav.reapeaks
│   │       ├── 06-260920_1501.wav.reapeaks
│   │       ├── 06-260920_1502.wav.reapeaks
│   │       ├── 06-260920_1513.wav.reapeaks
│   │       └── 06-260920_1514.wav.reapeaks
│   ├── Prokyns u sviti.RPP
│   ├── Prokyns u sviti.RPP-UNDO
│   └── Render
│       └── Prokyns u sviti.mp3
├── rotary nam.RPP
└── rotary nam.RPP-UNDO

25 directories, 336 files
```

```bash
[tim@tims-dell Pictures]$ tree -d -P "*screenshot*" --prune
.
└── Screenshots

2 directories
```

- - -
### 2. What command can be used to determine the type of file (for example, text or binary)? Give an example.
The 'file' command is used to determine the type of a file in Linux.
Unlike systems that rely solely on file extensions (like .txt or .exe), the 'file' command examines the actual content and internal header structure (magic numbers) of the file to determine whether it is plain text, executable binary, an image, a compressed archive, or another format.

```bash
[tim@tims-dell UNI]$ file Task.Linux.1.pdf
Task.Linux.1.pdf: PDF document, version 1.5 (zip deflate encoded)
[tim@tims-dell UNI]$ file -b title-list.docx
Microsoft Word 2007+
```

- - -
### 3. Master the skills of navigating the file system using relative and absolute paths. How can you go back to your home directory from anywhere in the filesystem?

Relative path:
```bash
[tim@tims-dell Pictures]$ cd ~/
[tim@tims-dell ~]$ cd ~/UNI
```

Absolute path:
```bash
[tim@tims-dell UNI]$ cd /home/tim/
[tim@tims-dell ~]$ 
```

- - -
### 4. Become familiar with the various options for the 'ls' command. Give examples of listing directories using different keys. Explain the information displayed on the terminal using the '-l' and '-a' switches.

- Basic listing:
```bash
ls
```
Lists files and folders in the current directory in standard format.

- Human-readable sizes ('-h' combined with '-l'):
```bash
ls -lh
```
Displays file sizes in dynamic units like K, M, or G instead of raw bytes.

- Sort by modification time ('-t' and '-r'):
```bash
ls -lt    # Newest files first
ls -ltr   # Oldest files first (Reverse order)
```

- Classify file types with indicators ('-F'):
```bash
ls -F
```
Appends symbols to entries (e.g., '/' for directories, '*' for executables).

- Recursive listing (-R):
```bash
ls -R
```
Lists the contents of the current directory and all subdirectories.

'-a' (All) shows hidden files alongside visible ones.
```bash
[tim@tims-dell ~]$ ls -a
 .               .icons            .viminfo                        Screencasts
 ..              .local            .vital                         'Surge XT'
 .bash_history   .npm              .vst3                           UNI
 .bash_logout    .nv               .w3m                            perf.data
 .bash_profile   .password-store   .wget-hsts                      repos
 .bashrc         .pki              .zshenv                         tracing_on
 .cache          .plan             .zshrc                          turbostat_after_desktop_fix.log
 .cargo          .profile         'Audio Assault'                  turbostat_load_test.log
 .config         .rustup           Desktop                         turbostat_minfloor60.log
 .docker         .si_apack         Documents                       turbostat_no_daemon.log
 .drumgizmo      .sigstore         Downloads                       turbostat_perfgov_LOADED.log
 .gitconfig      .silabs           Pictures                        turbostat_thermald_LOADED.log
 .gnupg          .ssh              REAPER-config-backup-20260917
 .gtkrc-2.0      .var              RPR
```

'-l' (Long format) displays detailed metadata for every file and folder in columns.
```bash
[tim@tims-dell ~]$ cd ~/UNI
[tim@tims-dell UNI]$ ls -l
total 10196
-rw-r--r-- 1 tim tim   16992 Sep 12 18:15  Task.Linux.1.pdf
-rw-r--r-- 1 tim tim   10500 Sep 17 15:49  title-list.docx
-rw-r--r-- 1 tim tim   20161 Sep 17 15:11 ''$'\320\221\320\224''.md'
-rw-r--r-- 1 tim tim  961897 Sep 16 19:36 ''$'\320\233\320\265\320\272\321\206\320\270\321\217'' 01_'$'\321\203\320\272\321\200''.pdf'
-rw-r--r-- 1 tim tim  981251 Sep 16 19:36 ''$'\320\233\320\265\320\272\321\206\320\270\321\217'' 02_'$'\321\203\320\272\321\200''.pdf'
-rw-r--r-- 1 tim tim 3616807 Sep  4 22:15 ''$'\320\236\320\277\320\270\321\201'' '$'\320\262\320\260\321\200\321\226\320\260\320\275\321\202\321\226\320\262'' OpenGL.docx'
-rw-r--r-- 1 tim tim 4474095 Sep  4 21:21 ''$'\320\236\320\277\320\270\321\201'' '$'\320\262\320\260\321\200\321\226\320\260\320\275\321\202\321\226\320\262'' OpenGL.docx.pdf'
-rw-r--r-- 1 tim tim   14715 Sep 17 15:56 ''$'\320\237\321\200\320\265\320\264\320\274\320\265\321\202\320\275\320\260'' '$'\320\276\320\261\320\273\320\260\321\201\321\202\321\214''.docx'
-rw-r--r-- 1 tim tim  267157 Aug  5 11:26 ''$'\320\241\321\202\321\200\320\265\320\273\321\214\320\275\321\226\320\272\320\276\320\262'' '$'\320\224\320\276\320\264\320\260\321\202\320\272\320\276\320\262\320\260'' '$'\321\203\320\263\320\276\320\264\320\260'' 2026.pdf'
-rw-r--r-- 1 tim tim   54271 Aug  5 11:27 ''$'\320\241\321\202\321\200\320\265\320\273\321\214\320\275\321\226\320\272\320\276\320\262'' '$'\320\224\320\276\320\264\320\260\321\202\320\272\320\276\320\262\320\260'' '$'\321\203\320\263\320\276\320\264\320\260'' 2026_Validation_Report.pdf'
```
"- rw- r-- r-- 1 tim tim   16992 Sep 12 18:15   Task.Linux.1.pdf"
- '-' -- file type. Specifies the file type. A leading '-' indicates a regular file (rather than 'd' for directory, 'l' for symbolic link, 'b' = Block Device, c' = Character Device; question #14).
- 'rw-r--r--' -- Permissions
  - The access permissions split into three triplets:
    - Owner ('rw-'): User tim can read and write.
    - Group ('r--'): Group tim can read only.
    - Others ('r--'): All other users can read only.
- '1' -- Hard Links. The number of hard links pointing to this file inode.
- 'tim' -- Owner. The username of the account that owns this file.
- 'tim' -- Group. The group assigned to this file.
- '16992' -- The size of the file in bytes (~17 KB).
- 'Sep 12 18:15' -- The date and time the file content was last modified.
- 'Task.Linux.1.pdf' -- The actual name of the file.

- - -
### 5. Perform the following sequence of operations:
- create a subdirectory in the home directory;
```bash
[tim@tims-dell ~]$ mkdir ~/test_dir
```
- in this subdirectory create a file containing information about directories located in the root directory (using I/O redirection operations);
```bash
[tim@tims-dell ~]$ ls -l / > ~/test_dir/root_info.txt
```
- view the created file;
```bash
[tim@tims-dell ~]$ cat ~/test_dir/root_info.txt
total 20
lrwxrwxrwx   1 root root    7 Oct 12  2025 bin -> usr/bin
drwx------   6 root root 4096 Jan  1  1970 boot
drwxr-xr-x  24 root root 4960 Sep 25 20:31 dev
drwxr-xr-x   1 root root 4462 Sep 25 17:30 etc
drwxr-xr-x   1 root root    6 Jul 17 22:14 home
lrwxrwxrwx   1 root root    7 Oct 12  2025 lib -> usr/lib
lrwxrwxrwx   1 root root    7 Oct 12  2025 lib64 -> usr/lib
drwxr-xr-x   1 root root    0 Oct 12  2025 mnt
drwxr-xr-x   1 root root   58 Sep  4 13:04 opt
dr-xr-xr-x 591 root root    0 Sep 25 17:30 proc
drwxr-x---   1 root root  108 Sep 13 16:33 root
drwxr-xr-x  40 root root  880 Sep 25 22:41 run
lrwxrwxrwx   1 root root    7 Oct 12  2025 sbin -> usr/bin
drwxr-xr-x   1 root root   14 Jul 17 22:09 srv
dr-xr-xr-x  13 root root    0 Sep 25 17:30 sys
drwxrwxrwt  18 root root  500 Sep 25 22:56 tmp
drwxr-xr-x   1 root root  154 Sep 25 17:30 usr
drwxr-xr-x   1 root root  126 Sep 25 17:30 var
```
- copy the created file to your home directory using relative and absolute addressing.
```bash
[tim@tims-dell ~]$ cp /home/tim/test_dir/root_info.txt /home/tim/root_info_abs.txt
[tim@tims-dell ~]$ cd ~/test_dir     
[tim@tims-dell test_dir]$ cp root_info.txt ../root_info_rel.txt
```
- delete the previously created subdirectory with the file requesting removal;
```bash
[tim@tims-dell ~]$ rm -ri test_dir
rm: descend into directory 'test_dir'? y
rm: remove regular file 'test_dir/root_info.txt'? y
rm: remove directory 'test_dir'? y
```
- delete the file copied to the home directory.
```bash
[tim@tims-dell ~]$ rm ~/root_info_abs.txt ~/root_info_rel.txt
```

- - -
### 6. Perform the following sequence of operations:
- create a subdirectory test in the home directory;
```bash
[tim@tims-dell ~]$ mkdir ~/test
```
- copy the .bash_history file to this directory while changing its name to labwork2;
```bash
[tim@tims-dell ~]$ cp ~/.bash_history ~/test/labwork2
```
- create a hard and soft link to the labwork2 file in the test subdirectory;
```bash
[tim@tims-dell ~]$ cd ~/test
[tim@tims-dell test]$ ln labwork2 hard_labwork2
[tim@tims-dell test]$ ln -s labwork2 soft_labwork2
```
- how to define soft and hard link, what do these concepts;

In Linux, a file consists of two main parts: an inode (metadata containing permissions, owner, and block pointers) and the data blocks stored on disk.

    Hard Link:

        Definition: A hard link is an additional directory entry (file name) pointing directly to the same inode as the target file.

        Key Behavior: It acts as an exact duplicate entry for the file content. Both file names share the exact same inode number, file size, and permissions. Deleting one hard link does not affect the data as long as at least one hard link pointing to the inode exists.

        Limitations: Cannot span across different filesystems or partitions, and cannot link directly to directories (by default).

    Soft (Symbolic) Link:

        Definition: A soft link (or symlink) is a special standalone file containing a text path pointing to another file's name.

        Key Behavior: It functions like a shortcut in Windows. It has its own unique inode number and depends entirely on the target file existing at the relative or absolute path specified.

        Limitations: If the original target file is deleted, renamed, or moved, the soft link becomes broken (a "dangling link").

- change the data by opening a symbolic link. What changes will happen and why
```bash
[tim@tims-dell test]$ echo "Adding new line" >> soft_labwork2
```

  What Happens: The new text appears in all three files (labwork2, hard_labwork2, and soft_labwork2).

  Why: When you open or write to a symbolic link, the operating system automatically resolves the target path inside the link and performs the operation directly on the original target file (labwork2). Since hard_labwork2 points to the exact same inode and storage blocks as labwork2, any modifications affect the actual underlying file data on disk, which is shared by all links.

- rename the hard link file to hard_lnk_labwork2;
```bash
[tim@tims-dell test]$ mv hard_labwork2 hard_lnk_labwork2
```
- rename the soft link file to symb_lnk_labwork2 file;
```bash
[tim@tims-dell test]$ mv soft_labwork2 symb_lnk_labwork2
```
- then delete the labwork2. What changes have occurred and why?
```bash
[tim@tims-dell test]$ rm labwork2
[tim@tims-dell test]$ ls -l
total 20
-rw------- 1 tim tim 16238 Sep 25 23:25 hard_lnk_labwork2
lrwxrwxrwx 1 tim tim     8 Sep 25 23:20 symb_lnk_labwork2 -> labwork2
```
hard_lnk_labwork2:
  - Status: Fully functional and intact.
  - Why: Deleting a file in Linux decrements the inode's link count by 1. Because hard_lnk_labwork2 still points to that inode, the link count remains at 1, so the operating system keeps the underlying disk blocks. You can still read and edit the file normally through hard_lnk_labwork2.

symb_lnk_labwork2:
  - Status: Broken link (dangling symlink).
  - Why: The symbolic link stores the literal filename text "labwork2". Because labwork2 no longer exists in the directory, attempting to read symb_lnk_labwork2 results in a "No such file or directory" error.

- - -
### 7. Using the 'locate' utility, find all files that contain the 'squid' and 'traceroute' sequence.
```bash
[tim@tims-dell ~]$ locate squid | grep traceroute
[tim@tims-dell ~]$ locate -i squid | grep -i traceroute
[tim@tims-dell ~]$ locate squid
/usr/share/apparmor/extra-profiles/usr.sbin.squid
/usr/share/projectM/presets/presets_tryptonaut/amandio c - pole - shf fab candiria pull ap5+ selectro-electronic afield asquid.milk
/usr/share/vim/vim92/syntax/squid.vim
[tim@tims-dell ~]$ locate traceroute
/etc/apparmor.d/usr.sbin.traceroute
/usr/share/zsh/functions/Completion/Unix/_tcptraceroute
```

- - -
### 8. Determine which partitions are mounted in the system, as well as the types of these partitions.
```bash
[tim@tims-dell ~]$ lsblk -f
NAME FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sda                                                                         
`-sda1
     exfat  1.0   T7    6C77-D1E1                                           
zram0
     swap   1     zram0 8f9d027a-ab80-4e3e-a723-3cf11311fddd                [SWAP]
nvme0n1
|                                                                           
|-nvme0n1p1
|    vfat   FAT32       AE06-4FE0                                           
|-nvme0n1p2
|                                                                           
|-nvme0n1p3
|    ntfs               E8DE0863DE082BFE                                    
|-nvme0n1p4
|    ntfs               665AE02C5ADFF731                                    
|-nvme0n1p5
|    vfat   FAT32 ESP   E2D3-9264                               1.4G    76% /boot
`-nvme0n1p6
     btrfs              39e4e0f0-336a-4c2e-9d53-a1fc6888f4af  213.2G    45% /var/tmp
                                                                            /var/log
                                                                            /srv
                                                                            /root
                                                                            /var/cache
                                                                            /home
                                                                            /

```
```bash
[tim@tims-dell ~]$ lsblk -b
NAME        MAJ:MIN RM          SIZE RO TYPE MOUNTPOINTS
sda           8:0    0 2000398934016  0 disk 
`-sda1        8:1    0 2000396321280  0 part 
zram0       253:0    0   33313259520  0 disk [SWAP]
nvme0n1     259:0    0 1024209543168  0 disk 
|-nvme0n1p1 259:1    0     209715200  0 part 
|-nvme0n1p2 259:2    0      16777216  0 part 
|-nvme0n1p3 259:3    0  592765255680  0 part 
|-nvme0n1p4 259:4    0     893386752  0 part 
|-nvme0n1p5 259:5    0    6442450944  0 part /boot
`-nvme0n1p6 259:6    0  423054278656  0 part /var/tmp
                                             /var/log
                                             /srv
                                             /root
                                             /var/cache
                                             /home
                                             /

```
```bash
[tim@tims-dell ~]$ df -Th
Filesystem     Type      Size  Used Avail Use% Mounted on
/dev/nvme0n1p6 btrfs     394G  179G  214G  46% /
devtmpfs       devtmpfs   16G     0   16G   0% /dev
tmpfs          tmpfs      16G  1.2M   16G   1% /dev/shm
efivarfs       efivarfs  438K  243K  191K  57% /sys/firmware/efi/efivars
tmpfs          tmpfs     6.3G  2.4M  6.3G   1% /run
none           tmpfs     1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none           tmpfs     1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
tmpfs          tmpfs      16G  4.0K   16G   1% /tmp
/dev/nvme0n1p6 btrfs     394G  179G  214G  46% /home
/dev/nvme0n1p6 btrfs     394G  179G  214G  46% /var/cache
/dev/nvme0n1p6 btrfs     394G  179G  214G  46% /root
/dev/nvme0n1p6 btrfs     394G  179G  214G  46% /srv
/dev/nvme0n1p6 btrfs     394G  179G  214G  46% /var/log
/dev/nvme0n1p5 vfat      6.0G  4.6G  1.5G  77% /boot
/dev/nvme0n1p6 btrfs     394G  179G  214G  46% /var/tmp
tmpfs          tmpfs     3.2G  100K  3.2G   1% /run/user/1000

```

- - -
### 9. Count the number of lines containing a given sequence of characters in a given file.
To count the number of lines containing a specific sequence of characters (a string or pattern) in a file, use the 'grep' command with the '-c' (count) flag.
```bash
grep -c "pattern" filename
```
Examples
- Basic count: count how many lines in logfile.txt contain the word error:
```bash
grep -c "error" logfile.txt
```

- Case-Insensitive count ('-i'): count lines matching "error", "ERROR", "Error", etc.:
```bash
grep -ci "error" logfile.txt
```

- Exact Word Match ('-w'): count lines containing the exact word "error" (ignoring words like "errors" or "errorcode"):
```bash
grep -cw "error" logfile.txt
```

- Using 'grep' with 'wc -l' (i used it for inspecting strange behaviour of my hardware with linux):
```bash
grep "pattern" filename | wc -l
```

- - -
### 10. Using the 'find' command, find all files in the '/etc' directory containing the "host" character sequence.

- Find Files with "host" in Their File Name
```bash
[tim@tims-dell ~]$ sudo find /etc -type f -name "*host*"
[sudo] password for tim: 
/etc/host.conf
/etc/hosts
/etc/avahi/hosts
/etc/ImageMagick-7/type-ghostscript.xml
/etc/hostname
/etc/apparmor.d/abstractions/hosts_access
```

- Find Files with "host" Inside Their File Contents
```bash
[tim@tims-dell ~]$ sudo find /etc -type f -exec grep -l "host" {} +
/etc/pacman.d/gnupg/openpgp-revocs.d/3998AE354F145C2DBAF9CFD30C4E80E0291DD7BC.rev
/etc/pacman.d/gnupg/pubring.kbx~
/etc/pacman.d/gnupg/pubring.kbx
/etc/pacman.d/mirrorlist.pacnew
/etc/pacman.d/cachyos-mirrorlist.pacnew
/etc/pacman.d/cachyos-v4-mirrorlist.pacnew
/etc/pacman.d/cachyos-v3-mirrorlist.pacnew
/etc/pacman.d/mirrorlist-backup
/etc/pacman.d/mirrorlist
/etc/host.conf
/etc/hosts
/etc/nsswitch.conf
/etc/skel/.config/micro/syntax/apacheconf.yaml
/etc/skel/.config/micro/syntax/bat.yaml
/etc/skel/.config/micro/syntax/conky.yaml
/etc/skel/.config/micro/syntax/fish.yaml
/etc/skel/.config/micro/syntax/mpdconf.yaml
/etc/skel/.config/micro/syntax/nu.yaml
/etc/skel/.config/micro/syntax/perl.yaml
...(and so on)
```

- - -
### 11. List all objects in /etc that contain the ss character sequence. How can I duplicate a similar command using a bunch of grep?
```bash
[tim@tims-dell ~]$ sudo find /etc -name "*ss*"
[sudo] password for tim: 
/etc/pacman.d/gnupg/S.gpg-agent.ssh
/etc/nsswitch.conf
/etc/skel/.config/micro/syntax/css.yaml
/etc/ssl
/etc/ssl/certs/Buypass_Class_2_Root_CA.pem
/etc/ssl/certs/Buypass_Class_3_Root_CA.pem
/etc/ssl/certs/DigiCert_Assured_ID_Root_G2.pem
/etc/ssl/certs/DigiCert_Assured_ID_Root_G3.pem
/etc/ssl/certs/D-TRUST_Root_Class_3_CA_2_2009.pem
/etc/ssl/certs/D-TRUST_Root_Class_3_CA_2_EV_2009.pem
/etc/ssl/certs/NetLock_Arany__Class_Gold__F__tan__s__tv__ny.pem
/etc/ssl/certs/SwissSign_RSA_TLS_Root_CA_2022_-_1.pem
/etc/ssl/certs/T-TeleSec_GlobalRoot_Class_2.pem
/etc/ssl/certs/T-TeleSec_GlobalRoot_Class_3.pem
/etc/ssl/openssl.cnf
/etc/ssl/openssl.cnf.dist
/etc/pam.d/chpasswd
/etc/pam.d/passwd
/etc/pam.d/sshd
/etc/security/access.conf
/etc/systemd/user/pipewire-session-manager.service
/etc/systemd/user/graphical-session-pre.target.wants
/etc/systemd/user/graphical-session.target.wants
/etc/ca-certificates/extracted/cadir/Buypass_Class_2_Root_CA.pem
...(and so on)

[tim@tims-dell ~]$ sudo find /etc | grep "ss"
/etc/pacman.d/gnupg/S.gpg-agent.ssh
/etc/nsswitch.conf
/etc/skel/.config/micro/syntax/css.yaml
/etc/ssl
/etc/ssl/certs
/etc/ssl/certs/ca-bundle.crt
/etc/ssl/certs/ca-certificates.crt
/etc/ssl/certs/java
/etc/ssl/certs/java/README
/etc/ssl/certs/java/cacerts
/etc/ssl/certs/002c0b4f.0
/etc/ssl/certs/01419da9.0
/etc/ssl/certs/0179095f.0
/etc/ssl/certs/04f60c28.0
/etc/ssl/certs/062cdee6.0
...(and so on)
```

- - -
### 12. Organize a screen-by-screen print of the contents of the /etc directory. Hint: You must use stream redirection operations.

```bash
ls -l /etc | less
```

How It Works

    'ls -l /etc': Lists the contents of '/etc' in long format (showing permissions, size, owner, etc.).

    '|' (Pipe Operator): Redirects the standard output ('stdout') of 'ls' into the standard input ('stdin') of the 'less' command instead of printing everything directly to the terminal screen at once.

    'less': A terminal pager that displays text one screenful at a time.

- - -
### 13. What are the types of devices and how to determine the type of device? Give examples.

| Device Type | Code | Description | Examples |
| --- | --- | --- | --- |
| Block Device | 'b' | Transfers data in fixed-size blocks (e.g., 512 bytes or 4 KB). Supports random access to any part of the storage. | Hard drives ('/dev/sda'), NVMe drives ('/dev/nvme0n1'), USB flash drives. |
| Character Device | 'c' | Transfers data character-by-character (stream of bytes). Unbuffered, sequential access. | Terminals ('/dev/tty'), keyboards, serial ports ('/dev/ttyS0'), '/dev/null'. |
| Network Interface | N/A | Handled via network sockets rather than '/dev' device nodes. | Ethernet ('eth0', 'enp3s0'), Wi-Fi ('wlan0'), Loopback ('lo'). |
| Pipe / FIFO | 'p' | Named pipe allowing inter-process communication (IPC). | Devices created with 'mkfifo'. |
| Socket | 's' | Special file used for inter-process communication across system boundaries. | UNIX domain sockets (e.g., '/dev/log'). |

- - -
### 14. How to determine the type of file in the system, what types of files are there?
| File | Type | Symbol | Code | Description | Examples |
| --- | --- | --- | --- | --- | --- |
| Regular File | '-' | Standard data files (text, compiled binaries, images, archives, video). | 'document.txt', s'cript.sh', 'image.png' |
| Directory | 'd' | A special file containing a list of other file names and pointers to their inodes. | '/home/user', '/etc', '/var' |
| Symbolic Link | 'l' | A shortcut file containing a text path pointing to another file or directory. | '/lib' -> '/usr/lib' |
| Block Device | 'b' | A hardware file that reads/writes data in buffered blocks (storage media). | '/dev/sda', '/dev/nvme0n1' |
| Character Device | 'c' | A hardware file that reads/writes data as a stream of single bytes (unbuffered). | '/dev/tty', '/dev/null', '/dev/random' |
| Named Pipe (FIFO) | 'p' | A pipe file used for inter-process communication (one process writes, another reads). | Created via 'mkfifo my_pipe' |
| Socket | 's' | A network/system socket used for direct, two-way process communication. | '/var/run/docker.sock', '/dev/log' |

- - -
### 15. * List the first 5 directory files that were recently accessed in the /etc directory.

```bash
[tim@tims-dell ~]$ sudo ls -ldu /etc/*/ | head -n 5
[sudo] password for tim: 
drwxr-xr-x 1 root root  304 Jul 17 22:13 /etc/ImageMagick-7/
drwxr-xr-x 1 root root   74 Jul 17 22:13 /etc/ModemManager/
drwxr-xr-x 1 root root  160 Jul 17 22:13 /etc/NetworkManager/
drwxr-xr-x 1 root root   14 Jul 17 22:11 /etc/OpenCL/
drwxr-xr-x 1 root root   48 Jul 17 22:11 /etc/UPower/
```
