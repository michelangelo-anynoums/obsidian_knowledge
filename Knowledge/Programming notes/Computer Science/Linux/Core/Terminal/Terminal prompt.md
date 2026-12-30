# 🐧 Linux Terminal Prompt

> [!important] The **terminal prompt** tells you who you are, which machine you're using, and where you are working.

## 🔍 Prompt structure

```bash
user@host:~$
```

|Part|Meaning|
|---|---|
|`user`|Current username|
|`@`|Separates user and host|
|`host`|Computer name|
|`:`|Separates host and location|
|`~`|User's home directory|
|`$`|Regular user prompt|

## 💻 Common prompt symbols

```bash
user@host:~$       # Regular user
root@host:~#       # Root user
user@host:/etc$    # Working in /etc
user@host:/$       # Working at filesystem root
```

## 📂 Understanding locations

```bash
~       # Home directory
/       # Filesystem root
.       # Current directory
..      # Parent directory
```

Example:

```bash
user@host:~/Documents$
```

You're logged in as `user`, working on `host`, inside the `Documents` folder.

## ⚡ Important: `$` vs `#`

- `$` → Regular user (normal permissions).
- `#` → Root user (administrator privileges).

**Remember:** The prompt is information, not a command. You type your commands after it.

---

# 🐚 Linux Terminal, Console & Shells

> [!abstract] Overview A terminal is where you interact with Linux. A shell interprets your commands, while the kernel handles communication with the system.

## 🧩 1. Understanding the terminology

|Term|Definition|
|---|---|
|**Terminal**|Interface used to interact with a shell.|
|**Console**|System-level terminal, traditionally connected directly to the computer.|
|**Shell**|Program that interprets and executes commands.|
|**CLI**|Command-Line Interface. Text-based interaction with a system.|
|**GUI**|Graphical User Interface. Interaction through windows and icons.|
|**TTY**|Teletypewriter; a terminal interface provided by Linux.|
|**PTY**|Pseudo-terminal; a virtual terminal used by terminal emulators and SSH.|
|**Prompt**|Text indicating that the shell is ready for a command.|
|**Kernel**|Core of Linux, responsible for managing hardware and system resources.|

### 🔄 How everything connects

```
USER
  │
  ▼
TERMINAL EMULATOR
  │
  ▼
SHELL (Bash, Zsh, Fish...)
  │
  ▼
COMMAND / PROGRAM
  │
  ▼
KERNEL
  │
  ▼
HARDWARE
```

💡 **Example:** You type `ls` in your terminal. The shell executes the command, and the program interacts with the kernel to retrieve directory information.

---

## 🖥️ 2. Terminal vs Console vs Shell

### Terminal

A program providing an interface for text-based interaction.

Examples:

- GNOME Terminal
- Konsole
- Xfce Terminal
- Alacritty
- Kitty

### Console

A terminal connected directly to the system.

Linux provides virtual consoles that you can access using:

```
CTRL + ALT + F3
```

Switch back to your graphical session using its corresponding function key (often `F2` or `F1`).

### Shell

A command interpreter that accepts commands and executes programs.


```
whoami
pwd
ls -la
```

Common shells include Bash, Zsh and Fish.

---

## 🐚 3. Different Types of Linux Shells

### 1. Bash — Bourne Again Shell

One of the most widely used Linux shells.

- Default on many Linux distributions.
- Supports scripting and automation.
- Compatible with many traditional shell scripts.

```bash
echo "Hello Linux"

# Show current shell
echo $SHELL
```

### 2. Zsh — Z Shell

An interactive shell known for customization and productivity.

- Advanced tab completion.
- Powerful autocompletion.
- Themes and plugins.
- Popular with Oh My Zsh.

```bash
echo $ZSH_VERSION
```

### 3. Fish — Friendly Interactive Shell

Designed to be user-friendly and intuitive.

- Syntax highlighting.
- Autosuggestions.
- Convenient tab completion.
- User-friendly configuration.

```bash
echo $FISH_VERSION
```

### 4. Sh — Bourne Shell

The traditional Unix shell.

- Lightweight.
- Commonly used for shell scripting.
- Provides basic command interpretation.

```bash
sh script.sh
```

### 5. Dash — Debian Almquist Shell

A lightweight POSIX-oriented shell.

- Fast startup.
- Minimal resource usage.
- Frequently used for system scripts.

```bash
dash script.sh
```

### 6. Ksh — KornShell

A shell combining interactive features with powerful scripting capabilities.

- Advanced scripting.
- Command history.
- Arithmetic operations.

```bash
ksh
```

### 📊 Shell comparison

|Shell|Main characteristic|
|---|---|
|`bash`|General-purpose and widely used|
|`zsh`|Customization and productivity|
|`fish`|User-friendly experience|
|`sh`|Traditional shell interface|
|`dash`|Lightweight and fast|
|`ksh`|Advanced scripting|

---

## 🔎 4. How to Identify Your Shell

```bash
# Your configured login shell
echo $SHELL

# Current shell process
ps -p $$ -o comm=

# List installed shells
cat /etc/shells

# Find available shell executables
which bash
which zsh
which fish
```

⚠️ **Important:** `$SHELL` usually shows your configured login shell, not necessarily the shell currently running.

---

## ⚙️ 5. Changing Your Default Shell

Check available shells:

```bash
cat /etc/shells
```

Change to Zsh:

```bash
chsh -s /bin/zsh
```

Change to Bash:

```bash
chsh -s /bin/bash
```

Log out and back in to apply the change.

Start another shell temporarily:

```bash
bash
zsh
fish
```

Exit the current shell:

```bash
exit
```

---
