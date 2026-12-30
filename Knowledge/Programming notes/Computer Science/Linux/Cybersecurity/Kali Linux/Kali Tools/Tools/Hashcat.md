# 🔐 Hashcat — Quick Resume

> [!important] 🔐 Hashcat is a command-line password recovery and auditing tool. 
> It can test candidate passwords against password hashes using different attack techniques and is commonly used by security professionals to assess password strength.

## 1. ⚙️ Basic Syntax

```bash
hashcat [options] hashfile [wordlist]
```

A typical command looks like:

```bash
hashcat -m 0 -a 0 hashes.txt passwords.txt
```

- `-m` = hash mode 🔢
    
- `-a` = attack mode ⚔️
    
- `hashes.txt` = file containing hashes 📄
    
- `passwords.txt` = candidate password list 📋
    

## 2. 🔎 Find Hash Modes

List available hash types:

```bash
hashcat --example-hashes
```

> [!tip] You can also search the output for the hash type you're working with.

For example, MD5 uses mode:

```
0
```

So an MD5 audit could be:

```bash
hashcat -m 0 -a 0 hashes.txt passwords.txt
```

## 3. 🎯 Attack Modes

The most important attack modes are:

### 📖 Dictionary attack — `-a 0`

Tests passwords from a wordlist:

```bash
hashcat -m 0 -a 0 hashes.txt passwords.txt
```

### 🔢 Brute-force / mask attack — `-a 3`

Tests candidates matching a defined pattern:

```bash
hashcat -m 0 -a 3 hashes.txt '?d?d?d?d'
```

> [!warning] Here `?d` represents a digit, so the example tests four-digit candidates.

Useful built-in mask characters include:

```
?l  lowercase letters
?u  uppercase letters
?d  digits
?s  special characters
?a  all supported character classes
```

Example:
```bash
hashcat -m 0 -a 3 hashes.txt '?u?l?l?l?d?d'
```

> [!important] This represents a six-character pattern such as an uppercase letter, three lowercase letters, followed by two digits.

## 4. 🔓 Show Recovered Passwords

After a successful recovery, display the results with:

```bash
hashcat -m 0 hashes.txt --show
```

The output generally contains the original hash and its recovered password.

## 5. 📊 Check Hashcat Status

While Hashcat is running, press:

```
s
```

This displays information such as progress, speed, estimated time, and current attack status.

Other useful controls include:

```
p    pause
r    resume
q    quit
```

## 6. 🚀 Benchmark Your System

To see how fast your system can process different hash algorithms:

```bash
hashcat -b
```

> [!important] This is useful for understanding available CPU/GPU performance before an authorized audit.

# 🔐 Hashcat – Rules Usage

## 🧩 What Are Rules?

> [!important] Hashcat rules modify words from a wordlist to generate additional password candidates.

For example:

```
password
```

can become:

```
Password
password1
password123
password!
Password123
```

> [!danger] This can make a dictionary attack much more effective without needing a huge wordlist.

## ⚙️ Basic Usage

Use the `-r` option:

```bash
hashcat -m 22000 -a 0 handshake.hc22000 wordlist.txt -r rules/best64.rule
```

Common built-in rule files are located under:

```
/usr/share/hashcat/rules/
```

For example:

```bash
ls /usr/share/hashcat/rules/
```

## 💡 Useful Example

Using the `best64.rule` ruleset:

```bash
hashcat -m 22000 -a 0 handshake.hc22000 /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```

> [!warning] This takes each word from `rockyou.txt` and applies the transformations defined in `best64.rule`.

### 🔄 Simple Workflow

```
Wordlist 📋
   ↓
Rules 🧩
   ↓
Modified Password Candidates 🔑
   ↓
Hashcat 🔐
```

> [!tip] 💡 Start simple Try `best64.rule` first. If that doesn't produce results, consider a larger or more targeted ruleset.

## 🔐 Hashcat — Custom Rules Syntax

> [!abstract] 🎯 Goal Create custom password-mutation rules in Hashcat to generate password variations for authorized security testing.

## 1. 📝 Rule Syntax

|Rule|Meaning|Example|
|---|---|---|
|`l`|Convert to lowercase|`PASSWORD` → `password`|
|`u`|Convert to uppercase|`password` → `PASSWORD`|
|`c`|Capitalize first letter|`password` → `Password`|
|`$1`|Append `1`|`pass` → `pass1`|
|`^!`|Prepend `!`|`pass` → `!pass`|
|`r`|Reverse the word|`hello` → `olleh`|
|`sa@`|Replace `a` with `@`|`pass` → `p@ss`|

> [!Warning] ⚠️ One rule per line = separate transformation. Multiple commands on one line = combined transformation. Every word can produce multiple candidate passwords.

## 2. 📂 Create Your Own Rule File

Create a file named `custom.rule`:

```bash
c
c$1
c$!
l$123
sa@
```

Each line represents a separate rule.

## 3. ⚙️ Run Hashcat

```bash
hashcat -m 0 -a 0 hashes.txt wordlist.txt -r custom.rule
```

- `-m 0` — MD5 hash mode.
    
- `-a 0` — Dictionary attack mode.
    
- `-r` — Load custom rules.
    
- `hashes.txt` — File containing hashes.
    
- `wordlist.txt` — Base wordlist.
    

## 4. 🧠 Remember

- Rules modify words from your wordlist.
    
- Each rule line is applied separately to each candidate word.
    
- Rule order matters because commands are processed from left to right.
    
- Use `hashcat --stdout wordlist.txt -r custom.rule` to preview generated candidates.
    

## 🖥️ --stdout flag command

> [!important] In Hashcat, `--stdout` lets you preview the password candidates generated from a wordlist and your rules without attempting to crack any hashes.

## 1. ⚙️ Basic syntax

```bash
hashcat --stdout wordlist.txt -r custom.rule
```

- `--stdout` — prints generated candidates to the terminal.
    
- `wordlist.txt` — your original words.
    
- `-r custom.rule` — applies the rules in your rule file.
    

## 2. 🧪 Practical example

Your `wordlist.txt`:

```
cat
dog
dragon
```

Your `custom.rule`:

```
c
$1
$!
```

Run:

```bash
hashcat --stdout wordlist.txt -r custom.rule
```

Expected output:

```
Cat
Dog
Dragon
cat1
dog1
dragon1
cat!
dog!
dragon!
```

> [!danger] Each rule is applied to each word, generating different password candidates.

## 3. 💾 Save the output to a file

```bash
hashcat --stdout wordlist.txt -r custom.rule > candidates.txt
```

Now `candidates.txt` contains the generated candidates, one per line.

# 🔐 Hashcat – Custom Charsets

## 🧩 What Are Custom Charsets?

> [!important] Hashcat lets you create your own character groups with `-1`, `-2`, `-3`, and `-4`.
These are useful with mask attacks (`-a 3`) when you want to control which characters can appear in each position.

### 🔤 Built-in Character Sets

|Symbol|Meaning|
|---|---|
|`?l`|lowercase letters|
|`?u`|uppercase letters|
|`?d`|digits|
|`?s`|special characters|
|`?a`|all printable characters|
|`?b`|all bytes|

## 🧱 Custom Groups

Define a custom charset with `-1`, `-2`, `-3`, or `-4`.

For example:

```bash
-1 ?d?d?d
```

This defines charset `?1` using the characters represented by three digit character sets.

Then use it in the mask:

```bash
?1?1?1
```

The general structure is:

```bash
-1 <characters>   →  ?1
-2 <characters>   →  ?2
-3 <characters>   →  ?3
-4 <characters>   →  ?4
```

## 📝 Example

Suppose you want to test a pattern where the password consists of:

```
3 digits + 3 lowercase letters
```

You could define:

```bash
-1 ?d
-2 ?l
```

and use:

```bash
?1?1?1?2?2?2
```

Complete example:

```bash
hashcat -m 22000 -a 3 handshake.hc22000 -1 ?d -2 ?l ?1?1?1?2?2?2
```

## 🔗 Combining Character Sets

> [!important] You can combine built-in sets when defining a custom charset.

For example:

```bash
-1 ?l?u
```

means `?1` contains lowercase and uppercase letters.

Then:

```bash
?1?1?1
```

tests three positions using that custom character set.

Another example:

```bash
-1 ?d?s
```

means `?1` contains digits and special characters.

## 📌 Quick Reference

```
-1 ?d       → ?1 = digits
-2 ?l       → ?2 = lowercase
-3 ?u       → ?3 = uppercase
-4 ?s       → ?4 = special characters
```

Example pattern:

```
-1 ?d -2 ?l
?1?1?1?2?2?2
```

Think of `-1` through `-4` as named character groups, and `?1` through `?4` as the groups you place inside the mask.

> [!tip] 💡 Easy way to remember `-1` defines the group → `?1` uses the group.

# 🔐 Hashcat – Mask Length Boundaries

## 📏 Testing a Range of Password Lengths

> [!abstract] Use `--increment` when you want Hashcat to test multiple password lengths.

For example, to test 8–10 characters:

```bash
hashcat -m 22000 -a 3 \
  --increment \
  --increment-min 8 \
  --increment-max 10 \
  handshake.hc22000 '?a?a?a?a?a?a?a?a?a?a'
```

Hashcat will try:

```
8 characters
9 characters
10 characters
```

## ⚙️ Options

|Option|Meaning|
|---|---|
|`--increment`|Enable variable-length masks|
|`--increment-min 8`|Minimum length = 8|
|`--increment-max 10`|Maximum length = 10|

## 🔗 With Custom Charsets

You can combine this with `-1` through `-4`:

```bash
hashcat -m 22000 -a 3 \
  -1 ?l?u?d \
  --increment \
  --increment-min 8 \
  --increment-max 10 \
  handshake.hc22000 '?1?1?1?1?1?1?1?1?1?1'
```

### 🧠 Remember

```
--increment-min 8
        ↓
   8 characters
        ↓
   9 characters
        ↓
  10 characters
        ↓
--increment-max 10
```

> [!tip] 💡 Simple rule `--increment-min` = where to start `--increment-max` = where to stop

# 📡 hcxtools – Installation & Usage with WPA Handshakes + Hashcat

## 🧩 What is hcxtools?

> [!important] `hcxtools` is a collection of tools for converting Wi-Fi capture files (`.cap`, `.pcap`, `.pcapng`) into formats that tools such as Hashcat and John the Ripper can use for offline password auditing.

The most important tool is:

```bash
hcxpcapngtool
```

## 1. 💻 Installation — Kali / Debian / Ubuntu

### ⭐ Recommended: Install with APT

```bash
sudo apt update
sudo apt install hcxtools
```

Verify the installation:

```bash
hcxpcapngtool -v
```

### 🔧 Alternative: Compile from Source

Install the required dependencies:

```bash
sudo apt install git build-essential libssl-dev zlib1g-dev libcurl4-openssl-dev
```

Clone and build the repository:

```bash
git clone https://github.com/ZerBea/hcxtools.git
cd hcxtools
make
sudo make install
```

## 2. 🔄 Basic Workflow

The general workflow is:

```
Capture (.cap / .pcapng) 📡
        ↓
hcxpcapngtool ⚙️
        ↓
.hc22000 file 📄
        ↓
Hashcat 🔐
```

## 3. 🔄 Convert WPA Handshake to Hashcat Format

### ⚙️ Basic Conversion

```bash
hcxpcapngtool -o handshake.hc22000 handshake-01.cap
```

### 📝 Conversion with ESSID Extraction


```bash
hcxpcapngtool -o handshake.hc22000 -E wordlist.txt handshake-01.cap
```

Options:

- `-o` → specifies the output hash file (`.hc22000`)
    
- `-E` → creates a wordlist from ESSIDs found in the capture
    

### ✅ Successful Conversion

Useful output to look for:

```
EAPOL pairs written to 22000 hash file...: 1
```

or:

```
RSN PMKID written to 22000 hash file.....: 1
```

If one of these indicates a hash was written, the conversion was successful.

## 4. 🔐 Crack with Hashcat

### ⚙️ Basic

```bash
hashcat -m 22000 handshake.hc22000 /usr/share/wordlists/rockyou.txt
```

### ⭐ Recommended

```bash
hashcat -m 22000 -a 0 -O -w 3 handshake.hc22000 /usr/share/wordlists/rockyou.txt
```

Where:

- `-m 22000` → WPA-PBKDF2-PMKID/EAPOL hash mode
    
- `-a 0` → dictionary attack
    
- `-O` → enable optimized kernels
    
- `-w 3` → use a higher workload profile
    

### 🔓 Show Cracked Passwords


```bash
hashcat -m 22000 handshake.hc22000 --show
```

## 5. 🛠️ Useful Extra Commands

### 📂 Convert Multiple Capture Files


```bash
hcxpcapngtool -o all.hc22000 *.cap
```

### 🧹 Filter Hashes


```bash
hcxhashtool -i handshake.hc22000 -o clean.hc22000
```

### 🔑 Generate Candidates from an SSID


```bash
hcxeiutool -s "YourNetworkName" -p candidates.txt
```

## 6. 🚀 Complete Example

### 1. 📡 Convert the Capture

```bash
hcxpcapngtool -o mywifi.hc22000 -E essids.txt handshake-01.cap
```

### 2. 🔐 Run Hashcat

```bash
hashcat -m 22000 -a 0 -O -w 3 mywifi.hc22000 /usr/share/wordlists/rockyou.txt
```

### 3. ✅ Check the Result

```bash
hashcat -m 22000 mywifi.hc22000 --show
```

## ⚡ Quick Tips

- Prefer the .hc22000 format and Hashcat mode 22000 — this is the modern format for WPA-PMKID/EAPOL hashes.
    
- `hcxpcapngtool` can process captures containing 4-way EAPOL handshakes and PMKIDs.
    
- Avoid modifying or "cleaning" the original `.cap` file with unrelated tools before processing it with `hcxpcapngtool`. Wireshark/tshark can be used for inspection.
    
- Captures can be compressed with `gzip`; `hcxpcapngtool` can read compressed capture files.

---

# 📚 Hashcat – Custom Dictionary Generation

## 🧩 What Is Custom Dictionary Generation?

> [!important] Custom dictionary generation means creating your own wordlists containing password candidates for authorized security auditing.
Hashcat can generate candidate passwords using its `--stdout` option, which allows you to save generated candidates into a dictionary file without performing a hash audit.

---

## 1. 🖥️ Generate a Dictionary Using Hashcat

Hashcat's `--stdout` option prints generated candidates to the terminal.

### 📂 Kali Linux – Wordlists & Hashcat Rules Paths

#### 📚 Wordlists

```bash
/usr/share/wordlists/
```

Example:

```bash
/usr/share/wordlists/rockyou.txt
```

If compressed:

```bash
/usr/share/wordlists/rockyou.txt.gz
```

Extract it:

```bash
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz
```

#### 🧩 Hashcat Rules

```bash
/usr/share/hashcat/rules/
```

Example:

```bash
/usr/share/hashcat/rules/best64.rule
```

#### 🔎 Quick Commands

List available wordlists:

```bash
ls /usr/share/wordlists/
```

List available rules:

```bash
ls /usr/share/hashcat/rules/
```

Basic syntax:

```bash
hashcat --stdout wordlist.txt
```

Save the output into a new dictionary:

```bash
hashcat --stdout wordlist.txt > mydictionary.txt
```

- `--stdout` → prints generated candidates.
- `wordlist.txt` → original wordlist.
- `>` → redirects the output.
- `mydictionary.txt` → newly generated dictionary.

---

## 2. 🧩 Generate a Dictionary Using Rules

You can combine Hashcat rules with `--stdout` to generate modified candidates.

Example:

```bash
hashcat --stdout wordlist.txt -r custom.rule
```

Save the generated candidates:

```bash
hashcat --stdout wordlist.txt -r custom.rule > mydictionary.txt
```

This applies the transformations defined in `custom.rule` to the original wordlist.

---

## 3. 📂 Check Your Generated Dictionary

Display its contents:

```bash
cat mydictionary.txt
```

Count the number of lines:

```bash
wc -l mydictionary.txt
```

Check for duplicate lines:

```bash
sort -u mydictionary.txt > unique_dictionary.txt
```

This creates a version containing unique entries.

---

## 4. 🔄 Use Your Dictionary with Hashcat

> [!warning] Once your dictionary is ready, you can use it in an authorized password audit.

Basic syntax:

```bash
hashcat -m HASHMODE -a 0 hashes.txt mydictionary.txt
```

- `-m` → specifies the hash mode.
- `-a 0` → dictionary attack mode.
- `hashes.txt` → file containing your test hashes.
- `mydictionary.txt` → your generated dictionary.

---

## 5. 🛠️ Other Dictionary Generation Tools

Several tools specialize in creating custom wordlists.

|Tool|Purpose|
|---|---|
|CeWL|Extracts words from website content.|
|Crunch|Generates character-based wordlists.|
|Mentalist|Builds custom wordlists.|
|CUPP|Creates personalized wordlists from supplied information.|

---

## 6. ⚡ Quick Tips

- `--stdout` → generate candidates without auditing hashes.
- `>` → save generated candidates to a file.
- `-r` → apply custom rules.
- `wc -l` → count dictionary entries.
- `sort -u` → remove duplicate entries.
- Keep your original wordlist unchanged so you can reuse it.

---

