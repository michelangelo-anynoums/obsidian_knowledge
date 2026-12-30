# 📁 01 — File & Directory Management

> [!abstract] Overview Essential Linux commands for navigating, creating, copying, moving, renaming, deleting, and managing files and directories.

---

## 📍 1. Navigation

### `pwd` — Print Working Directory

Displays your current location.

```bash
pwd
```

### `ls` — List Directory Contents

Lists files and directories.

```bash
ls              # List contents
ls -l           # Detailed list
ls -a           # Show hidden files
ls -lh          # Human-readable sizes
ls -lah         # All files + detailed view
ls -lt          # Sort by modification time
ls -ltr         # Oldest files first
ls -R           # List recursively
```

### `cd` — Change Directory

Moves between directories.

```bash
cd /home/user       # Absolute path
cd Documents        # Relative path
cd ..               # Parent directory
cd ../..            # Two levels up
cd ~                # Home directory
cd -                # Previous directory
cd /                # Root directory
```

**Path shortcuts:**

|Symbol|Meaning|
|---|---|
|`/`|Root directory|
|`~`|Home directory|
|`.`|Current directory|
|`..`|Parent directory|
|`-`|Previous directory|

---

## 📂 2. Creating Files & Directories

### `mkdir` — Make Directory

Creates directories.

```bash
mkdir projects              # Create directory
mkdir dir1 dir2 dir3        # Create multiple
mkdir -p projects/linux/01  # Create nested directories
mkdir -v new_folder         # Display created directory
```

### `touch` — Create Empty Files

Creates files or updates timestamps.

```bash
touch file.txt
touch file1.txt file2.txt
touch notes.md
touch /home/user/test.txt
```

---

## 📄 3. Reading Files

### `cat` — Display File Contents

Prints the entire file.

```bash
cat file.txt
cat file1.txt file2.txt
cat -n file.txt         # Show line numbers
```

### `less` — Read Files Page by Page

Useful for large files.

```bash
less file.txt
```

**Inside** **less**:

| Key     | Action        |
| ------- | ------------- |
| `Space` | Next page     |
| `b`     | Previous page |
| `Enter` | Next line     |
| `/word` | Search        |
| `q`     | Quit          |

### `head` — First Lines

Displays the beginning of a file.

```bash
head file.txt
head -n 5 file.txt
```

### `tail` — Last Lines

Displays the end of a file.

```bash
tail file.txt
tail -n 20 file.txt
tail -f log.txt       # Follow live updates
```

---

## ✏️ 4. Copying Files & Directories

### `cp` — Copy

Copies files and directories.

```bash
cp file.txt backup.txt
cp file.txt /home/user/Documents/
cp file1.txt file2.txt /backup/
cp -r folder/ backup/       # Copy directory
cp -i file.txt backup.txt   # Ask before overwriting
cp -v file.txt backup.txt   # Verbose output
cp -a folder/ backup/       # Preserve attributes
```

**Important options:**

|Option|Description|
|---|---|
|`-r`|Copy recursively|
|`-i`|Interactive confirmation|
|`-v`|Show operations|
|`-a`|Archive mode; preserve attributes|

---

## 🚚 5. Moving & Renaming

### `mv` — Move or Rename

Moves files and directories. Also renames them.

```bash
mv file.txt Documents/
mv file.txt new_name.txt
mv folder/ Documents/
mv file1.txt file2.txt /backup/
mv -i file.txt Documents/
mv -v file.txt Documents/
```

**Remember:**

```bash
mv old.txt new.txt
```

Renames `old.txt` to `new.txt`.

```bash
mv file.txt /home/user/Documents/
```

Moves `file.txt` into `Documents`.

---

## 🗑️ 6. Deleting Files & Directories

### `rm` — Remove Files

Permanently removes files.

```bash
rm file.txt
rm file1.txt file2.txt
rm -i file.txt          # Ask for confirmation
rm -v file.txt          # Verbose output
```

### `rmdir` — Remove Empty Directories

Only removes empty directories.

```bash
rmdir folder
rmdir dir1 dir2
```

### `rm -r` — Remove Directories Recursively

Removes directories and their contents.

```bash
rm -r folder/
rm -ri folder/          # Interactive removal
```

**⚠️ Important:**

```bash
rm -rf folder/
```

- `-r` → Recursive deletion.
- `-f` → Force deletion without confirmation.

> [!warning] `rm` does not normally move files to the trash. Deleted files may be difficult or impossible to recover. Double-check paths before using it.

---

## 🔎 7. Finding Files & Directories

### `find` — Search Filesystem

Searches for files and directories.

```bash
find . -name "file.txt"
find /home -name "*.txt"
find . -type f
find . -type d
find . -iname "*.jpg"
find . -empty
```

**Common options:**

|Option|Description|
|---|---|
|`-name`|Search by name|
|`-iname`|Case-insensitive name|
|`-type f`|Files only|
|`-type d`|Directories only|
|`-empty`|Empty files/directories|
|`-size`|Search by size|

**Search by size:**

```bash
find . -size +100M      # Larger than 100 MB
find . -size -10k       # Smaller than 10 KB
```

### `locate` — Find Files Quickly

Searches an indexed database.

```bash
locate file.txt
locate "*.pdf"
```

Update the database:

```bash
sudo updatedb
```

> [!tip] `find` vs `locate`
> 
> - `find` searches the filesystem directly.
> - `locate` searches a previously created index.

---

## 📏 8. File & Directory Information

### `file` — Identify File Type

Detects the type of a file.

```bash
file document.pdf
file image.png
file script.sh
```

### `stat` — Detailed File Information

Displays metadata about a file.

```bash
stat file.txt
```

Shows:

- File size
- Permissions
- Owner and group
- Inode number
- Access time
- Modification time
- Change time

### `du` — Disk Usage

Shows how much space files and directories use.

```bash
du file.txt
du -h folder/
du -sh folder/
du -sh *
du -ah
```

|Option|Description|
|---|---|
|`-h`|Human-readable sizes|
|`-s`|Summary only|
|`-a`|Include files|

### `df` — Disk Free Space

Shows available filesystem storage.

```bash
df
df -h
df -h /
```

> [!tip] `du` vs `df`
> 
> - `du` → Space used by files and directories.
> - `df` → Available and used filesystem space.

---

## 🔗 9. Links

Linux supports two main types of links.

### `ln` — Hard Link

Creates another directory entry pointing to the same inode.

```bash
ln original.txt hardlink.txt
```

- Shares the same inode.
- Both names reference the same file data.
- Normally cannot link directories.
- Cannot cross filesystem boundaries.

### `ln -s` — Symbolic Link

Creates a shortcut pointing to another file or directory.

```bash
ln -s original.txt symlink.txt
ln -s /home/user/Documents folder_link
```

- Has its own inode.
- Can point to files or directories.
- Can cross filesystem boundaries.
- Can become broken if the target is removed or moved.

**Comparison:**

|Feature|Hard Link|Symbolic Link|
|---|---|---|
|Same inode|Yes|No|
|Links directories|Normally no|Yes|
|Cross filesystem|No|Yes|
|Can become broken|No, while another hard link exists|Yes|

---

## 📝 10. Creating & Editing File Contents

### `echo` — Print or Write Text

Displays text or redirects it into files.

```bash
echo "Hello Linux"
echo "Hello" > file.txt
echo "New line" >> file.txt
```

- `>` → Overwrites file contents.
- `>>` → Appends to existing contents.

### `nano` — Terminal Text Editor

Opens a simple terminal-based editor.

```bash
nano file.txt
nano new_file.txt
```

**Useful shortcuts:**

|Shortcut|Action|
|---|---|
|`Ctrl + O`|Save|
|`Ctrl + X`|Exit|
|`Ctrl + K`|Cut line|
|`Ctrl + U`|Paste line|
|`Ctrl + W`|Search|

### `tee` — Write and Display

Writes input to a file and displays it simultaneously.

```bash
echo "Hello" | tee file.txt
echo "Another line" | tee -a file.txt
```

- `tee file.txt` → Overwrites.
- `tee -a file.txt` → Appends.

---

## 🔐 11. File Permissions & Ownership

Linux controls access to files and directories through three permission groups:

|Group|Symbol|Description|
|---|---|---|
|Owner|`u`|User who owns the file|
|Group|`g`|Users belonging to the file's group|
|Others|`o`|All other users|
|All|`a`|Owner, group and others|

### 🔑 Permission Types

|Permission|Symbol|Numeric|Description|
|---|---|---|---|
|Read|`r`|4|Read file contents / list directory contents|
|Write|`w`|2|Modify files / create or delete directory entries|
|Execute|`x`|1|Execute files / access directories|

---

### 11.1 `chmod` — Change Permissions

Changes the permissions of files and directories.

There are two ways to use `chmod`:

- **Symbolic mode:** Uses letters and operators (`+`, `-`, `=`).
- **Numeric mode:** Uses numbers (`755`, `644`, `700`).

#### A. Symbolic Mode (+, -, =)

**Basic syntax:**

```bash
chmod [who][operator][permission] file
```

**Who (permission group):**

|Letter|Meaning|
|---|---|
|`u`|Owner|
|`g`|Group|
|`o`|Others|
|`a`|Everyone|

**Operators:**

|Operator|Meaning|
|---|---|
|`+`|Add permission|
|`-`|Remove permission|
|`=`|Set exact permissions|

**Permission letters:**

|Letter|Meaning|
|---|---|
|`r`|Read|
|`w`|Write|
|`x`|Execute|

#### ➕ Add Permissions (+)

Adds permissions without removing existing ones.

```bash
chmod u+x script.sh
```

Adds execute permission to the owner.

```bash
chmod g+w file.txt
```

Adds write permission to the group.

```bash
chmod o+r file.txt
```

Allows others to read the file.

```bash
chmod a+x script.sh
```

Adds execute permission to everyone.

#### ➖ Remove Permissions (-)

Removes specific permissions.

```bash
chmod u-w file.txt
```

Removes write permission from the owner.

```bash
chmod g-x script.sh
```

Removes execute permission from the group.

```bash
chmod o-r file.txt
```

Removes read permission from others.

```bash
chmod a-w file.txt
```

Removes write permission from everyone.

#### 🟰 Set Exact Permissions (=)

Replaces existing permissions for the specified group.

```bash
chmod u=rwx file.txt
```

Sets owner permissions to read, write and execute.

```bash
chmod g=rx file.txt
```

Sets group permissions to read and execute.

```bash
chmod o=r file.txt
```

Sets others' permissions to read only.

```bash
chmod a=r file.txt
```

Sets everyone to read only.

**Important:** `=` replaces the existing permissions for the selected group, while `+` and `-` only add or remove specified permissions.

#### 🔀 Combining Permissions

You can combine multiple operations in one command.

```bash
chmod u+x,g+w file.txt
```

Adds execute to the owner and write to the group.

```bash
chmod u-x,g-r,o-w file.txt
```

Removes different permissions from different groups.

```bash
chmod ug+rw file.txt
```

Adds read and write permissions to owner and group.

```bash
chmod a+r file.txt
```

Adds read permission to everyone.

```bash
chmod u=rwx,g=rx,o= file.txt
```

Sets:

- Owner: `rwx`
- Group: `r-x`
- Others: `---`

#### B. Numeric Mode

Numeric permissions use the following values:

|Permission|Value|
|---|---|
|Read (`r`)|4|
|Write (`w`)|2|
|Execute (`x`)|1|

Add the values together to create a permission number.

|Number|Permissions|
|---|---|
|`7`|`rwx`|
|`6`|`rw-`|
|`5`|`r-x`|
|`4`|`r--`|
|`3`|`-wx`|
|`2`|`-w-`|
|`1`|`--x`|
|`0`|`---`|

**Examples:**

```bash
chmod 755 script.sh
```

- Owner: `rwx` (7)
- Group: `r-x` (5)
- Others: `r-x` (5)

```bash
chmod 644 file.txt
```

- Owner: `rw-` (6)
- Group: `r--` (4)
- Others: `r--` (4)

```bash
chmod 700 private.sh
```

- Owner: `rwx`
- Group: `---`
- Others: `---`

#### C. Recursive Permissions (-R)

Applies permissions to a directory and its contents.

```bash
chmod -R 755 folder/
chmod -R u+rwX folder/
```

**Useful option:**

|Option|Description|
|---|---|
|`-R`|Apply recursively|
|`-v`|Display changes|
|`-c`|Display only changed files|

> [!warning] Important Be careful with recursive permissions. Files and directories often need different permissions. Using `chmod -R 777` is generally unsafe.

---

### 11.2 `chown` — Change Ownership

Changes the owner and/or group associated with a file or directory.

**Basic syntax:**

```bash
chown [options] owner[:group] file
```

#### A. Change Owner

```bash
sudo chown alice file.txt
```

Changes the owner of `file.txt` to `alice`.

#### B. Change Owner and Group

```bash
sudo chown alice:developers file.txt
```

Changes:

- Owner → `alice`
- Group → `developers`

#### C. Change Only Group Using chown

```bash
sudo chown :developers file.txt
```

Changes the group without changing the owner.

#### D. Change Ownership of Multiple Files

```bash
sudo chown alice file1.txt file2.txt file3.txt
```

Changes the owner of all three files.

#### E. Change Ownership Recursively

```bash
sudo chown -R alice:developers projects/
```

Changes the owner and group of the directory and everything inside it.

#### F. Preserve Root Directory Ownership

```bash
sudo chown alice:developers /home/alice/file.txt
```

Changes ownership of a specific file.

**Common options:**

|Option|Description|
|---|---|
|`-R`|Apply recursively|
|`-v`|Show processed files|
|`-c`|Show only changed ownership|
|`--reference=FILE`|Copy ownership from another file|

**Example:**

```bash
sudo chown --reference=file1.txt file2.txt
```

Makes `file2.txt` have the same owner and group as `file1.txt`.

> [!info] Why use chown? Use `chown` when a file or directory belongs to the wrong user.
> 
> Example: A file created by `root` may need to belong to a normal user so that they can manage it without using `sudo`.

---

### 11.3 `chgrp` — Change Group Ownership

Changes the group associated with a file or directory without changing its owner.

**Basic syntax:**

```bash
chgrp [options] group file
```

#### A. Change Group of a File

```bash
sudo chgrp developers project.txt
```

Changes the group ownership of `project.txt` to `developers`.

The owner remains unchanged.

#### B. Change Group of Multiple Files

```bash
sudo chgrp developers file1.txt file2.txt
```

Changes the group of both files.

#### C. Change Group of a Directory

```bash
sudo chgrp developers projects/
```

Changes the group of the directory itself.

#### D. Change Group Recursively

```bash
sudo chgrp -R developers projects/
```

Changes the group ownership of:

- The directory.
- All subdirectories.
- All files inside.

#### E. Copy Group from Another File

```bash
sudo chgrp --reference=file1.txt file2.txt
```

Makes `file2.txt` use the same group as `file1.txt`.

**Common options:**

|Option|Description|
|---|---|
|`-R`|Apply recursively|
|`-v`|Display processed files|
|`-c`|Display only changed files|
|`--reference`|Copy group from another file|

> [!info] Why use chgrp? Useful when multiple users need access to shared files.
> 
> Example: A development team can share a directory belonging to the `developers` group.

**Permission structure:**

```bash
-rwxr-xr--
 │││││││││
 ││││││││└── Others: read
 │││││││└─── Others: no write
 ││││││└──── Others: no execute
 │││││└───── Group: read
 ││││└────── Group: no write
 │││└─────── Group: execute
 ││└──────── Owner: write
 │└───────── Owner: read
 └────────── Owner: execute
```
---

## 🧩 12. Useful Directory & File Utilities

### `basename` — Extract Filename

Removes the directory portion of a path.

```bash
basename /home/user/file.txt
# file.txt
```

Remove extension:

```bash
basename /home/user/file.txt .txt
# file
```

### `dirname` — Extract Directory Path

```bash
dirname /home/user/file.txt
# /home/user
```

### `realpath` — Resolve Absolute Path

```bash
realpath file.txt
```

Displays the absolute path of a file.

### `readlink` — Read Symbolic Link Target

```bash
readlink symlink.txt
readlink -f symlink.txt
```

### `tree` — Display Directory Structure

```bash
tree
tree -L 2
tree -a
tree -d
```

|Option|Description|
|---|---|
|`-L`|Limit directory depth|
|`-a`|Include hidden files|
|`-d`|Directories only|

Installation (if unavailable):

```bash
sudo apt install tree
```

---

## ⚡ 13. Wildcards & Special Characters

Wildcards help select multiple files without typing every filename.

|Character|Meaning|Example|
|---|---|---|
|`*`|Any number of characters|`*.txt`|
|`?`|Exactly one character|`file?.txt`|
|`[abc]`|One listed character|`file[123].txt`|
|`[0-9]`|One character in range|`file[0-9].txt`|

**Examples:**

```bash
ls *.txt
cp *.jpg Images/
rm file?.txt
ls document[123].pdf
```

**Special characters:**

|Character|Purpose|
|---|---|
|`>`|Redirect output (overwrite)|
|`>>`|Redirect output (append)|
|`\|`|Pipe output into another command|
|`&&`|Execute next command if previous succeeds|
|`;`|Execute commands sequentially|

**Examples:**

```bash
ls -l > files.txt
echo "Hello" >> notes.txt
ls -l | less
mkdir test && cd test
pwd ; ls
```

---
