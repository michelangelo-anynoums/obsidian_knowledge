# 📂 02 - File Viewing & Editing in Linux

> [!info] 🎯 Goal Learn how to view, read, create, edit, search, and modify files directly from the Linux terminal.

---

## 👀 1. Viewing Files

### `cat` — Display file contents

```bash
cat file.txt
cat file1.txt file2.txt
cat -n file.txt              # Show line numbers
cat -b file.txt              # Number non-empty lines
cat -A file.txt              # Show hidden characters
```

### `less` — Read files page by page

```bash
less file.txt
```

|Key|Action|
|---|---|
|`Space`|Next page|
|`b`|Previous page|
|`Enter`|Next line|
|`/word`|Search forward|
|`?word`|Search backward|
|`n`|Next match|
|`q`|Quit|

### `more` — Basic page-by-page viewing

```bash
more file.txt
```

### `head` — Display the beginning

```bash
head file.txt
head -n 10 file.txt         # First 10 lines
head -n 20 file.txt         # First 20 lines
head -c 100 file.txt        # First 100 bytes
```

### `tail` — Display the end

```bash
tail file.txt
tail -n 10 file.txt         # Last 10 lines
tail -n 20 file.txt         # Last 20 lines
tail -f logfile.log        # Follow live updates
tail -F logfile.log        # Follow file across rotation
```

### `nl` — Display numbered lines

```bash
nl file.txt
nl -ba file.txt             # Number all lines
```

### `tac` — Display file in reverse

```bash
tac file.txt
```

---

## 🔎 2. File Information

### `file` — Identify file type

```bash
file document.txt
file image.png
file *
```

### `stat` — Display detailed file information

```bash
stat file.txt
stat -c '%n %s bytes' file.txt
```

### `wc` — Count file contents

```bash
wc file.txt                 # Lines, words, bytes
wc -l file.txt              # Count lines
wc -w file.txt              # Count words
wc -c file.txt              # Count bytes
wc -m file.txt              # Count characters
```

### `du` — Display file size

```bash
du file.txt
du -h file.txt              # Human-readable size
du -sh folder/              # Total folder size
```

---

## ✏️ 3. Creating & Editing Files

### `touch` — Create an empty file

```bash
touch file.txt
touch file1.txt file2.txt
touch -c file.txt           # Do not create if missing
```

### `nano` — Simple terminal text editor

```bash
nano file.txt
nano -l file.txt            # Show line numbers
nano +10 file.txt           # Open at line 10
```

**Nano shortcuts:**

|Shortcut|Action|
|---|---|
|`Ctrl + O`|Save file|
|`Ctrl + X`|Exit|
|`Ctrl + W`|Search|
|`Ctrl + K`|Cut line|
|`Ctrl + U`|Paste|
|`Ctrl + \`|Search and replace|
|`Ctrl + G`|Help|
|`Alt + U`|Undo|
|`Alt + E`|Redo|

### `vim` — Advanced terminal editor

```bash
vim file.txt
vi file.txt
```

**Vim basic commands:**

|Command|Action|
|---|---|
|`i`|Insert before cursor|
|`a`|Insert after cursor|
|`o`|New line below|
|`O`|New line above|
|`Esc`|Normal mode|
|`:w`|Save|
|`:q`|Quit|
|`:wq`|Save and quit|
|`:q!`|Quit without saving|
|`dd`|Delete line|
|`yy`|Copy line|
|`p`|Paste|
|`u`|Undo|
|`Ctrl + r`|Redo|
|`/word`|Search|
|`n`|Next match|
|`gg`|First line|
|`G`|Last line|
|`:set number`|Show line numbers|

---

## 📝 4. Writing & Modifying File Contents

### `echo` — Write text into files

```bash
echo "Hello Linux" > file.txt
```

- `>` Overwrite file contents.
- `>>` Append text to file.

```bash
echo "New content" > file.txt
echo "Another line" >> file.txt
```

### `printf` — Write formatted text

```bash
printf "Hello Linux\n" > file.txt
printf "Name: %s\nAge: %d\n" "John" 25
```

### `tee` — Write and display simultaneously

```bash
echo "Hello" | tee file.txt
echo "New line" | tee -a file.txt
```

- `tee file.txt` — Overwrite.
- `tee -a file.txt` — Append.

### `>` — Redirect output

```bash
command > file.txt          # Overwrite
command >> file.txt         # Append
command 2> error.log        # Redirect errors
command &> output.log       # Redirect output and errors
```

### `cp` — Copy files

```bash
cp file.txt backup.txt
cp file.txt /home/user/
cp -i file.txt backup.txt   # Ask before overwrite
cp -n file.txt backup.txt   # Never overwrite
cp -v file.txt backup.txt   # Show operation
```

### `mv` — Move or rename files

```bash
mv old.txt new.txt
mv file.txt /home/user/
mv -i file.txt destination/
mv -v file.txt destination/
```

### `rm` — Remove files

```bash
rm file.txt
rm -i file.txt              # Confirm deletion
rm -f file.txt              # Force deletion
rm -r folder/               # Remove directory recursively
rm -ri folder/              # Interactive recursive removal
```

> [!warning] ⚠️ Careful `rm` permanently removes files in normal usage. There is no recycle bin by default. Double-check paths before using `rm -r` or `rm -f`.

---

## 🔧 5. Searching Inside Files

### `grep` — Search for text


```bash
grep "hello" file.txt
grep -i "hello" file.txt    # Ignore case
grep -n "hello" file.txt    # Show line numbers
grep -v "hello" file.txt    # Exclude matching lines
grep -c "hello" file.txt    # Count matches
grep -w "hello" file.txt    # Match whole word
grep -r "hello" folder/     # Search recursively
grep -l "hello" *.txt       # Show matching filenames
grep -E "cat|dog" file.txt  # Extended patterns
```

### `find` — Find files and directories

```bash
find . -name "file.txt"
find . -iname "file.txt"    # Ignore case
find . -type f              # Files only
find . -type d              # Directories only
find . -name "*.txt"        # All TXT files
find . -size +10M           # Larger than 10 MB
find . -mtime -7            # Modified within 7 days
```

### `locate` — Quickly find files

```bash
locate file.txt
locate "*.conf"
sudo updatedb               # Update locate database
```

_Note:_ _`locate`_ _may need to be installed and its database updated._

---

## 🔄 6. Modifying File Contents with `sed`

`sed` = Stream Editor.

Useful for replacing, deleting, and displaying lines.

### Replace text

```bash
sed 's/old/new/' file.txt
```

Replace first occurrence on each line.

```bash
sed 's/old/new/g' file.txt
```

Replace all occurrences.

### Edit file directly

```bash
sed -i 's/old/new/g' file.txt
```

Create a backup before editing:

```bash
sed -i.bak 's/old/new/g' file.txt
```

### Delete lines

```bash
sed '5d' file.txt          # Delete line 5 from output
sed '5,10d' file.txt       # Delete lines 5–10
sed '/hello/d' file.txt    # Delete matching lines
```

### Display specific lines

```bash
sed -n '5p' file.txt       # Display line 5
sed -n '1,10p' file.txt    # Display lines 1–10
sed -n '/hello/p' file.txt # Display matching lines
```

---

## 📋 7. Comparing Files

### `diff` — Compare two files

```bash
diff file1.txt file2.txt
diff -u file1.txt file2.txt
diff -y file1.txt file2.txt
```

### `cmp` — Compare files byte by byte

```bash
cmp file1.txt file2.txt
cmp -s file1.txt file2.txt
```

### `comm` — Compare sorted files

```bash
comm file1.txt file2.txt
comm -12 file1.txt file2.txt
```

_Files should be sorted before using_ _`comm`__._

---

## 🔗 8. Useful File Viewing Combinations

Combine commands using pipes (`|`).

```bash
cat file.txt | grep "error"
```

Display lines containing `error`.

```bash
cat file.txt | sort
```

Sort file contents alphabetically.

```bash
cat file.txt | uniq
```

Remove consecutive duplicate lines.

```bash
sort file.txt | uniq
```

Sort and remove duplicates.

```bash
grep -i "error" logfile.log | tail -n 10
```

Display the last 10 matching error lines.

```bash
cat -n file.txt | less
```

Read numbered file contents page by page.

```bash
find . -name "*.txt" | less
```

Browse a list of TXT files.

---

## 📌 9. Important Symbols & Operators

|Symbol|Meaning|Example|
|---|---|---|
|`>`|Redirect / overwrite|`echo Hi > file.txt`|
|`>>`|Append|`echo Hi >> file.txt`|
|`<`|Input redirection|`sort < file.txt`|
|`\|`|Pipe output|`cat file.txt \| less`|
|`2>`|Redirect errors|`cmd 2> error.log`|
|`&>`|Redirect all output|`cmd &> output.log`|
|`&&`|Run if previous succeeds|`cmd1 && cmd2`|
|`\|`|Run if previous fails|`cmd1 \| cmd2`|

---
