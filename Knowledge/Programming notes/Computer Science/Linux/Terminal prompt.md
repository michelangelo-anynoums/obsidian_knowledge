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

💡 **Quick tip:** Your prompt may look different depending on your Linux distribution and shell (Bash, Zsh, etc.).
