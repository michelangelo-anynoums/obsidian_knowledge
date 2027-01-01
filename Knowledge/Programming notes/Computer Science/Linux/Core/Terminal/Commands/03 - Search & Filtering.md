# 🔎 Linux 03 — Search & Filtering

> [!important] Find files, search text, and filter command output.

## 📁 1. `find` — Search for files

Find files and directories by name, type, or size.

```bash
# Find a file by name
find /home -name "notes.txt"

# Find all .txt files
find . -name "*.txt"

# Find directories only
find . -type d

# Find files only
find . -type f

# Find files larger than 100 MB
find . -size +100M
```

## 🔍 2. `grep` — Search inside files

Find specific words or patterns in text.

```bash
# Search for a word
grep "error" log.txt

# Ignore uppercase/lowercase
grep -i "error" log.txt

# Show matching line numbers
grep -n "error" log.txt

# Search recursively in directories
grep -r "password" /etc

# Show lines that DON'T match
grep -v "error" log.txt
```

## 📄 3. `cat`, `less` & `head` — Read files

```bash
# Display entire file
cat file.txt

# Read file page by page
less file.txt

# Show first 10 lines
head file.txt

# Show last 10 lines
tail file.txt

# Follow a log in real time
tail -f /var/log/syslog
```

## ⚙️ 4. Pipes `|` — Combine commands

Send the output of one command into another.

```bash
# Find errors in a log
cat log.txt | grep "error"

# List files and filter by extension
ls -l | grep ".txt"

# Count matching lines
grep -c "error" log.txt

# Show running processes containing ssh
ps aux | grep ssh
```

## 🎯 5. `sort`, `uniq` & `wc` — Organise output

```bash
# Sort alphabetically
sort names.txt

# Remove consecutive duplicates
sort names.txt | uniq

# Count lines
wc -l file.txt

# Count words
wc -w file.txt

# Count characters/bytes
wc -c file.txt
```

## 🔗 6. Useful combinations

```bash
# Find all Python files
find . -type f -name "*.py"

# Search for TODO inside Python files
grep -rn "TODO" --include="*.py" .

# Find the 5 largest files
find . -type f -printf '%s %p\n' | sort -nr | head -5

# Count how many times a word appears
grep -o "linux" file.txt | wc -l

# Find unique IP addresses in a log
grep -Eo '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' access.log | sort -u
```

---

## 🧠 Quick Reference

|Command|Purpose|
|---|---|
|`find`|Search for files|
|`grep`|Search inside text|
|`cat`|Display files|
|`less`|Read files page by page|
|`head`|First lines|
|`tail`|Last lines|
|`sort`|Sort output|
|`uniq`|Remove duplicates|
|`wc`|Count lines, words, bytes|
|`\|`|Connect commands|

### 💡 Remember

- `find` → Where is the file?
- `grep` → Where is the text?
- `|` → Pass output to another command.
- `sort | uniq` → Sort and remove duplicates.
- `grep -i` → Ignore case.

**Linux power comes from combining small commands. 🐧**
