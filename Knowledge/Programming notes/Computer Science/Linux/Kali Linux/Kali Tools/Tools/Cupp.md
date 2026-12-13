# 🎯 CUPP — Common User Passwords Profiler

> [!important] 🐉 A Kali Linux tool used to generate custom password wordlists based on information about a person.

## ⚡ Purpose

- Creates personalized password wordlists.
- Uses common personal details and password patterns.
- Useful for understanding password weaknesses during authorized security audits.

## 🖥️ Basic commands

```bash
# Check if CUPP is installed
command -v cupp

# Display available options
cupp -h

# Check the installed version (if supported)
cupp --version
```

### Interactive mode

```bash
cupp -i
```

> [!warning] This starts an interactive questionnaire. CUPP asks for profile details and uses them to generate a personalized wordlist.

## 🧠 How it works

```
Personal information
        |
        v
Password patterns
        |
        v
Custom wordlist
```

## 🔍 Example

Fictional profile:

```python
name = "Alex"
pet = "Rocky"
year = "1995"
```

Possible weak password patterns:

```
Alex1995
Rocky1995
AlexRocky
```

## 🛡️ Security takeaway

- Avoid personal information in passwords.
- Never reuse passwords.
- Use long, unique passwords.
- Enable MFA (Multi-Factor Authentication).

