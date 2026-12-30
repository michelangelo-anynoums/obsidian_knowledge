# ⚡ Vim Settings & Essential Plugins

A quick guide to improving Vim with essential settings and plugins.

---

## ⚙️ 1. Essential Settings

Add these settings to your `~/.vimrc` file.

|Setting|Description|
|---|---|
|`set number`|🔢 Show line numbers|
|`syntax enable`|🎨 Syntax highlighting|
|`set wrap`|📝 Wrap long lines|
|`set smartindent`|📐 Automatic indentation|
|`set tabstop=4`|↔️ Tab width|
|`set shiftwidth=4`|📏 Indentation width|
|`set expandtab`|🔄 Convert tabs to spaces|
|`set incsearch`|🔍 Search while typing|
|`set hlsearch`|✨ Highlight search results|
|`set mouse=a`|🖱️ Enable mouse support|

---

## 🔌 2. Essential Plugins

First, install **vim-plug**, the plugin manager.

### 📥 Install vim-plug

Run in your terminal:

```bash
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

### ⭐ Recommended Plugins

|Plugin|Purpose|
|---|---|
|`preservim/nerdtree`|📁 File explorer|
|`junegunn/fzf.vim`|🔍 Fuzzy file finder|
|`plasticboy/vim-markdown`|📝 Markdown support|
|`vim-airline/vim-airline`|🎨 Status bar|
|`tpope/vim-fugitive`|🌿 Git integration|
|`tpope/vim-surround`|✏️ Edit surrounding characters|
|`tpope/vim-commentary`|💬 Comment management|
|`neoclide/coc.nvim`|🤖 Auto-completion|
|`vvoovv/vim-obsidian`|💎 Obsidian support|

> [!NOTE]
> 
> - **fzf.vim** requires fzf to be installed separately.
> - **coc.nvim** requires Node.js.
> - Obsidian support is optional.

---

## 🛠️ 3. Example `.vimrc`

A simple configuration combining the settings and plugins.

```vim
" =========================
" ⚙️ BASIC SETTINGS
" =========================

set number
syntax enable
set wrap
set smartindent
set tabstop=4
set shiftwidth=4
set expandtab
set incsearch
set hlsearch
set mouse=a


" =========================
" 🔌 PLUGINS
" =========================

call plug#begin('~/.vim/plugged')

Plug 'preservim/nerdtree'
Plug 'junegunn/fzf.vim'
Plug 'plasticboy/vim-markdown'
Plug 'vim-airline/vim-airline'
Plug 'tpope/vim-fugitive'
Plug 'tpope/vim-surround'
Plug 'tpope/vim-commentary'
Plug 'neoclide/coc.nvim', {'branch': 'release'}
Plug 'vvoovv/vim-obsidian'

call plug#end()
```

### 🚀 Install Plugins

Open Vim and run:

```vim
:PlugInstall
```

> [!SUCCESS] Remember **Keep Vim simple, fast, and productive!** ⚡