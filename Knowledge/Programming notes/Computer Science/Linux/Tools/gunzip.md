# 🐧 gunzip — Decompress files in Linux

> [!important] What is gunzip? `gunzip` is a Linux command used to decompress `.gz` files. 
> It restores the original file from its compressed version.

## ⚡ Basic syntax


```bash
gunzip file.gz
```

Decompresses `file.gz` and creates `file`.

## 🛠️ Common examples

**1. Decompress a file**

```bash
gunzip archive.gz
```

**2. Keep the original compressed file**

```bash
gunzip -k archive.gz
```

**3. Show decompression details**

```bash
gunzip -v archive.gz
```

**4. Test file integrity (without extracting)**

```bash
gunzip -t archive.gz
```

**5. Decompress multiple files**

```bash
gunzip file1.gz file2.gz file3.gz
```

**6. Decompress to standard output**

```bash
gunzip -c archive.gz
```

**7. Force decompression**

```bash
gunzip -f archive.gz
```

## 🔍 Useful options

|Option|Description|
|---|---|
|`-k`|Keep original `.gz` file|
|`-v`|Display details|
|`-t`|Test file integrity|
|`-c`|Output to terminal (stdout)|
|`-f`|Force decompression|
|`-r`|Process directories recursively|

## 💡 Practical tip

You can also use `gzip -d` to decompress files:

```bash
gzip -d archive.gz
```

Both commands perform the same basic operation.

## 🎯 Quick takeaway

- `gunzip` → decompress `.gz` files.
- `gunzip -k` → decompress and keep the original.
- `gunzip -t` → check file integrity.
- `gunzip -c` → decompress without creating a file.