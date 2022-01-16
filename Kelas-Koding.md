# Intro

Selamat Datang di Kelas Coding oleh Garasi Ngulik!

Wiki ini dibuat untuk menyimpan "kurikulum" kelas coding Garasi Ngulik dengan tujuan untuk memberikan "real experience" tentang "gaya" dan "standard" tools, process, dan workflow di perusahaan-perusahaan IT.

## Setup Development Environment

### Windows

1. Install [Chocolatey](https://chocolatey.org)
1. Install [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install) dengan distro Ubuntu
1. Install zsh dan [Oh My Zsh](https://ohmyz.sh) opsional tapi sangat direkomendasikan
1. Install [Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701#activetab=pivot:overviewtab)
1. Install [Homebrew](https://brew.sh/) di Ubuntu (WSL2)

### MacOS

1. Install [iTerm2](https://iterm2.com/)
1. Install zsh dan [Oh My Zsh](https://ohmyz.sh) opsional tapi sangat direkomendasikan
1. Install [Homebrew](https://brew.sh/) di Ubuntu (WSL2)
1. Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835)
1. Install Xcode CLI Tools

```bash
sudo xcode-select --install
```

### Linux (Ubuntu)

1. Install zsh dan [Oh My Zsh](https://ohmyz.sh) opsional tapi sangat direkomendasikan
1. Install [Homebrew](https://brew.sh/)
1. Install `build-essential`

```bash
sudo apt update;
sudo apt install build-essential
```

### General

Berikut adalah beberapa software atau tools tambahan yang perlu di install di komputer. Untuk pengguna Windows, install semua tools berikut didalam sesi WSL2 menggunakan Windows Terminal. Untuk pengguna MacOS dan Linux, jalankan semua perintah ini di sesi terminal seperti biasa.

1. Install [Git](https://git-scm.com/downloads)
1. Install [Visual Studio Code](https://code.visualstudio.com)
1. Install [asdf](https://asdf-vm.com) using Homebrew
   ```bash
   brew install asdf
   ```
1. Install [asdf-nodejs](https://github.com/asdf-vm/asdf-nodejs)
   ```bash
   asdf plugin add nodejs
   ```
1. Install `asdf-python` compile requirements
   ```bash
   sudo apt-get update;
   sudo apt-get install make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
   ```
1. Install [asdf-python](https://github.com/danhper/asdf-python) plugin
   ```
   asdf plugin add python
   ```

## Install NodeJS

1. Install NodeJS `14.x` LTS menggunakan `asdf`
   ```
   asdf install nodejs 14.18.3
   ```
1. Install NodeJS `16.x` LTS menggunakan `asdf`
   ```
   asdf install nodejs 16.13.2
   ```
1. Set versi NodeJS untuk system global
   ```
   asdf global nodejs 16.13.2
   ```