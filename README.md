# My DotFiles for Linux/macOS

![alt text](https://i.imgur.com/NXZrNSl.png)

This is my personalized Linux/WSL2 dotfiles.
Configurations include predefined aliases, functions, vim settings, scripts for the installation of various CLI utilities and software.

Currently using macOS M4

### Contents

* [Installation](#installation)
* [macOS Setup with Homebrew](#macos-setup-with-homebrew)
* [Aliases and functions](#aliases-and-functions)
* [ZSH](#zsh)
* [VIM](#vim)
* [VSCode](#vs-code)

## Installation

1. Clone repo `git clone https://github.com/victory-sokolov/dotfiles`
2. Installation of environment is defined in Makefile, execute `make` to see available commands. Check `make install` command which will set-up base development environment and soft link `dotfiles` like `aliases`, `function` and etc.

![](https://i.imgur.com/pwsL7mm.png)

## macOS Setup with Homebrew

For macOS users, you can quickly install all command-line tools and GUI applications using the provided Homebrew files.

### Prerequisites

Install [Homebrew](https://brew.sh) if you haven't already:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Installation

Install all command-line tools and GUI applications using the provided Homebrew files.

```bash
   cd macos
   brew bundle --file Brewfile
   brew bundle --file Caskfile
   ```

### Interactive package selection

After loading the dotfiles ZSH configuration, run `brewfzf` to interactively choose packages from the `Brewfile` and `Caskfile` with fzf. Use Tab to select or deselect packages, then press Enter to install them. This requires `fzf` to be installed.

### SSH Commit Signing

Git commits are signed using SSH keys. After setup, add your SSH public key to GitHub as a **Signing Key**:

1. Go to https://github.com/settings/ssh/new
2. Paste your public key: `cat ~/.ssh/id_ed25519.pub`
3. Select **Signing Key** as the key type
4. Click "Add SSH key"

### What gets installed

**Brewfile** includes:
- Development tools (Git, Node.js, Go, Rust, Python, etc.)
- Terminal utilities (fzf, ripgrep, bat, lsd, etc.)
- DevOps tools (Docker, Kubernetes, Terraform, etc.)
- System monitoring tools
- AI/CLI tools

**Caskfile** includes:
- Development applications (VS Code, Warp, Claude Code)
- Browsers (Chrome, Firefox)
- Design tools (Figma)
- Productivity apps (Raycast, Obsidian, Spotify)
- Programming fonts (Fira Code, Hack Nerd Font, etc.)

## Aliases and functions

You can list all available custom aliases and functions via the following commands:

* aliases - `lalias`
* functions - `fhelp`

Run `archive-pdfs [folder]` to create `pdfs.zip` in the given folder (the
current folder by default). It includes PDFs in subfolders, including hidden
folders, and leaves the original files unchanged. An existing `pdfs.zip` is not
overwritten. The `zip` command must be installed.

## ZSH

List of ZSH plugins I use

* [git](https://github.com/robbyrussell/oh-my-zsh/tree/master/plugins/git) - Git aliases
* [extract](https://github.com/thetic/extract) - extracts all types of archives
* [sudo](https://github.com/hcgraf/zsh-sudo) - press ESC twice to prepend command with sudo
* [npm](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/npm) - npm aliases
* [react-native](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/react-native) ReactNative aliases
* [web-search](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/web-search)  - aliases for searching with Google, Wiki, Bing, YouTube
* [you-should-use](https://github.com/MichaelAquilina/zsh-you-should-use) - reminds you to use defined aliases
* [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) - suggests commands as you type
* [zsh-completions](https://github.com/zsh-users/zsh-completions) - zsh autocomplete
* [z](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/z) -  tracks your most visited directories and allows you to access them with few keystrokes
* [kubectl](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/kubectl) Kubernetes aliases
* [encode64](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/encode64) base64 encode/decoder
* [docker](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/docker) docker autocompletion

## VIM

NeoVim + NerdTree

![](https://i.imgur.com/x6Vy2Qx.png)

### Plugins

## VS Code

I'm using the default VS code Theme as well I like [Cobalt2](https://marketplace.visualstudio.com/items?itemName=wesbos.theme-cobalt2itemName=wesbos.theme-cobalt2) theme

List of [Extensions](vscode/extensions.md) that I use


## Try out with Docker

Inside dotfiles directory run: `docker build . -t dotfiles --rm`
Run: `docker run -it dotfiles`
