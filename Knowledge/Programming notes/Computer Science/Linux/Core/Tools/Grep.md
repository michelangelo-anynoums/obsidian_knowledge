# 🔎 Linux — `grep` | Search Text

> [!abstract] Search for words, patterns and specific information inside files and command output.

## 1. 🔍 Basic Search

```bash
# Search for a word
grep "error" log.txt

# Search multiple files
grep "error" file1.txt file2.txt

# Search in all files in a directory
grep "error" *

# Search recursively in directories
grep -r "error" .
```

## 2. ⚙️ Useful Options

|Option|Description|
|---|---|
|`-i`|Ignore uppercase/lowercase|
|`-n`|Show line numbers|
|`-r`|Search recursively|
|`-v`|Show lines without a match|
|`-c`|Count matching lines|
|`-l`|Show filenames only|
|`-w`|Match whole words|
|`-o`|Show only matching text|
|`-E`|Use extended regular expressions|
|`-A`|Show lines after match|
|`-B`|Show lines before match|
|`-C`|Show lines around match|

### Examples

```bash
# Ignore case
grep -i "linux" file.txt

# Show line numbers
grep -n "error" log.txt

# Show lines without the word
grep -v "success" log.txt

# Count matching lines
grep -c "error" log.txt

# Show filenames containing a match
grep -rl "error" /var/log

# Match complete words only
grep -w "root" /etc/passwd
```

## 3. 📂 Search Multiple Files

```bash
# Search all .txt files
grep "hello" *.txt

# Search specific file types recursively
grep -r --include="*.log" "error" .

# Exclude specific file types
grep -r --exclude="*.bak" "error" .

# Search in a specific directory
grep -r "failed" /var/log
```

## 4. 🧩 Search with Context

Display surrounding lines to understand the result.

```bash
# 3 lines after the match
grep -A 3 "error" log.txt

# 3 lines before the match
grep -B 3 "error" log.txt

# 3 lines before and after
grep -C 3 "error" log.txt
```

## 5. 🎯 Regular Expressions

Use patterns to search for more than exact words.

```bash
# Lines starting with root
grep "^root" /etc/passwd

# Lines ending with bash
grep "bash$" /etc/passwd

# Lines containing error or warning
grep -E "error|warning" log.txt

# Lines containing a number
grep -E "[0-9]" file.txt

# Lines containing exactly 3 digits
grep -E "[0-9]{3}" file.txt

# Lines containing one of several characters
grep -E "[abc]" file.txt
```

### Important Regex Symbols

|Symbol|Meaning|Example|
|---|---|---|
|`^`|Start of line|`^root`|
|`$`|End of line|`bash$`|
|`.`|Any character|`h.t`|
|`*`|Zero or more|`ab*`|
|`+`|One or more (ERE)|`ab+`|
|`?`|Zero or one (ERE)|`colou?r`|
|`[]`|Character set|`[abc]`|
|`[^]`|Negated character set|`[^0-9]`|
|`\|`|OR (basic regex)|`cat\|dog`|

## 6. 🔗 GREP + Pipes

Combine `grep` with other Linux commands.

```bash
# Search running processes
ps aux | grep ssh

# Find errors in system logs
journalctl | grep -i "error"

# Search files in a directory
ls -l | grep ".txt"

# Count failed login entries
grep -i "failed" auth.log | wc -l

# Show unique matching lines
grep "error" log.txt | sort | uniq

# Find a specific process
ps aux | grep -i "firefox"
```

## 7. 🛠️ Practical Examples

```bash
# Find users with bash as their shell
grep "/bin/bash" /etc/passwd

# Find active-looking IP addresses in a log
grep -Eo '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' access.log

# Find configuration entries
grep -n "Port" /etc/ssh/sshd_config

# Find lines that are not comments
grep -v "^#" config.txt

# Find lines that are not empty
grep -v "^$" file.txt

# Search for TODO in project files
grep -rn "TODO" .
```

## 8. 🧠 Quick Reference

|Command|What it does|
|---|---|
|`grep "word" file`|Search for a word|
|`grep -i`|Ignore case|
|`grep -n`|Show line numbers|
|`grep -r`|Search recursively|
|`grep -v`|Invert the match|
|`grep -c`|Count matches|
|`grep -l`|Show matching filenames|
|`grep -w`|Match whole words|
|`grep -E`|Extended regex|
|`grep -A/-B/-C`|Show surrounding lines|

---

### 💡 Remember

- `grep` = Global Regular Expression Print.
- It searches text, not filenames.
- `-i` = Ignore case.
- `-r` = Search directories recursively.
- `-v` = Reverse the search.
- `-E` = More powerful pattern matching.
- `|` = Combine `grep` with other commands.

