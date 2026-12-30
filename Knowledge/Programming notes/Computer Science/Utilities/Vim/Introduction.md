# ⚡ Vim Basics & Essential Commands

> [!important] **Vim** is a powerful, lightweight text editor designed for keyboard-based editing.
It's known for its **speed, flexibility, and efficiency**. Although it has a learning curve, mastering Vim makes editing text, code, and Markdown much faster.

> [!TIP] Why Vim?
> 
> - ⚡ Fast and efficient editing.
> - ⌨️ Keyboard-based workflow.
> - 🎯 Precise text navigation.
> - 📝 Great for coding and Markdown notes.

![[vim-logo.svg|235]]

---

## 🎮 1. Understanding Vim Modes

Vim works with four main modes:

|Mode|Purpose|Shortcut|
|---|---|---|
|🟢 Normal|Navigate and edit|`Esc`|
|✏️ Insert|Type text|`i`|
|🔵 Visual|Select text|`v`|
|⚙️ Command|Execute commands|`:`|

> [!IMPORTANT] Remember **Press** **Esc** **to return to Normal Mode** from Insert or Visual Mode.

---

## 🚀 2. Opening Vim

Open an existing file or create a new one:

```bash
vim filename.txt
```

> [!NOTE] If the file doesn't exist, Vim creates it when you save.

---

## 🧭 3. Basic Navigation

All navigation commands work in **Normal Mode**.

### Arrow Movement

| Key | Action   |
| --- | -------- |
| `h` | ⬅️ Left  |
| `j` | ⬇️ Down  |
| `k` | ⬆️ Up    |
| `l` | ➡️ Right |

### Word Movement

|Key|Action|
|---|---|
|`w`|Next word|
|`b`|Previous word|
|`e`|End of word|

### Line & Paragraph Movement

|Key|Action|
|---|---|
|`0`|Beginning of line|
|`$`|End of line|
|`{`|Previous paragraph|
|`}`|Next paragraph|

---

## ✏️ 4. Editing Text

Enter **Insert Mode** to start typing.

|Key|Action|
|---|---|
|`i`|Insert before cursor|
|`a`|Insert after cursor|
|`o`|New line below|
|`O`|New line above|
|`Esc`|Return to Normal Mode|

---

## 💾 5. Saving & Exiting

Essential commands for saving your work and closing Vim.

|Command|Action|
|---|---|
|`:w`|💾 Save file|
|`:wq`|💾 Save and quit|
|`:q`|🚪 Quit|
|`:q!`|❌ Quit without saving|
|`ZZ`|Save and quit|

> [!WARNING] Be careful! `:q!` discards unsaved changes.

---

## 🗑️ 6. Deleting Text

|Key|Action|
|---|---|
|`x`|Delete character|
|`dw`|Delete word|
|`dd`|Delete entire line|
|`D`|Delete to end of line|

---

## ↩️ 7. Undo & Redo

|Key|Action|
|---|---|
|`u`|↩️ Undo|
|`Ctrl + r`|↪️ Redo|

---

## 🔍 8. Search & Replace

### Search

|Command|Action|
|---|---|
|`/text`|Search forward|
|`?text`|Search backward|
|`n`|Next result|
|`N`|Previous result|

### Replace

|Command|Action|
|---|---|
|`:s/old/new/g`|Replace in current line|
|`:%s/old/new/g`|Replace throughout the file|

---

## 📋 9. Copy, Cut & Paste

In Vim, copying is called **Yanking**.

|Key|Action|
|---|---|
|`yy`|Copy entire line|
|`yw`|Copy word|
|`y$`|Copy to end of line|
|`dd`|Cut entire line|
|`p`|Paste after cursor|
|`P`|Paste before cursor|

---

## 🔵 10. Visual Mode

Use Visual Mode to select and manipulate text.

|Key|Action|
|---|---|
|`v`|Select characters|
|`V`|Select entire lines|
|`Ctrl + v`|Select text blocks|
|`d`|Cut selection|
|`y`|Copy selection|

---

## ⭐ 11. Quick Reference

Your essential Vim commands at a glance.

|Action|Shortcut|
|---|---|
|🟢 Normal Mode|`Esc`|
|✏️ Insert Mode|`i`|
|🔵 Visual Mode|`v`|
|⚙️ Command Mode|`:`|
|💾 Save|`:w`|
|🚪 Save & Quit|`:wq`|
|❌ Force Quit|`:q!`|
|↩️ Undo|`u`|
|↪️ Redo|`Ctrl + r`|
|🔍 Search|`/text`|
|🗑️ Delete Line|`dd`|
|📋 Copy Line|`yy`|
|📌 Paste|`p`|

---

## 🔗 Related Notes

- [[Plugin setup]]

