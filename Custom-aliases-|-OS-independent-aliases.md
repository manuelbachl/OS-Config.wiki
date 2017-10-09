## Overview

* [Shell/Terminal](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#shellterminal)
* [System-related](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#system-related)
* [Web-related](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#web-related)
* [Navigarion](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#navigation)
* [List files/directories](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#list-filesdirectories)
* [File/directory manipulation](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#filedirectory-manipulation)
* [File permissions](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#file-permissions)
* [Key-management](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-independent-aliases#key-management)

### Shell/Terminal

| Alias | Replacement | Description |
|----------|-------------------|-----------------------------|
| `n` | `nano` | Shortcut for nano |
| `edit` | `nano` | Shortcut for nano |
| `sn` | `sudo nano` | Shortcut for nano with sudo |
| `sedit` | `sudo nano` | Shortcut for nano with sudo |
| `zshrc` | `sedit ~/.zshrc` | Edit .zshrc |
| `bashrc` | `sedit ~/.bashrc` | Edit .bashrc |
| `src` | `source ~/.zshrc` | Reload your zsh config |
| `reload` | `source ~/.zshrc` | Reload your zsh config |
| `c` | `clear` | Clear terminal |
| `h` | `history` | Show history |
| `q` | `exit` | Aliases for `exit` |
| `quit` | `exit` | Aliases for `exit` |

### System-related

| Alias | Replacement | Description |
|----------|---------------|-------------------------------------------|
| `df` | `df -h` | Show human readable disk space statistics |
| `reboot` | `sudo reboot` | Force sudo on `reboot` |

### Web-related

| Alias | Replacement | Description |
|------------|----------------------|--------------------------------------------------------------|
| `ping` | `ping -c 5` | Stop after sending count ECHO_REQUEST packets |
| `fastping` | `ping -c 10 -s.2` | Do not wait interval 1 second on ping |
| `header` | `curl -I` | Get web server headers |
| `headerc` | `curl -I --compress` | Find out if remote server supports gzip / mod_deflate or not |
| `wget` | `wget -c` | Resume wget by default |
| `ports` | `netstat -tulanp` | Show all used ports |

### Navigation

| Alias | Replacement | Description |
|-------------|------------------------------------|----------------------------------------------------------------------------------------|
| `home` | `cd $HOME` | Go to users home directory |
| `cd..` | `cd ..` | Get rid of command not found |
| `...` | `../../..` | Move 3 levels up |
| `....` | `../../../..` | Move 4 levels up |
| `.....` | `../../../../..` | Move 5 levels up |
| `......` | `../../../../../..` | Move 6 levels up |
| `.......` | `../../../../../../..` | Move 7 levels up |
| `........` | `../../../../../../../..` | Move 8 levels up |
| `.........` | `../../../../../../../../..` | Move 9 levels up |
| `.2` | `../..` | Move 2 levels up |
| `.3` | `../../..` | Move 3 levels up |
| `.4` | `../../../..` | Move 4 levels up |
| `.5` | `../../../../..` | Move 5 levels up |
| `.6` | `../../../../../..` | Move 6 levels up |
| `.7` | `../../../../../../..` | Move 7 levels up |
| `.8` | `../../../../../../../..` | Move 8 levels up |
| `.9` | `../../../../../../../../..` | Move 9 levels up |
| `cpwd` | `pwd &#124; xclip -selection clipboard` | Copy the current working directory to the clipboard *(requires xclip to be installed)* |

### List files/directories

| Alias | Replacement | Description |
|--------|----------------------------------------------------------------------------------------|--------------------------------------------------------------|
| `ll` | `ls -la` | Use a long listing format |
| `lh` | `ls -lahXG` | Use a long listing format but human readable |
| `l.` | `ls -lad .* --color=auto` | Show hidden files |
| `lsa` | `ls -lAhF --group-directories-first` | Group directories first |
| `tree` | `ls -R &#124; grep ":$" &#124; sed -e 's/:$//' -e 's/[^-][^\/]*\//--/g' -e 's/^/,/' -e 's/-/&#124;/'` | Display the directory structure recursively in a tree format |

### File/directory manipulation

| Alias | Replacement | Description |
|---------|-------------|-------------------------------------|
| `mkdir` | `mkdir -pv` | Create parent directories on demand |
| `rm` | `rm -I` | Add extra protection against mistakes |
| `rmr` | `rm -rI` | Add extra protection against mistakes |
| `rmrf` | `rm -rfI` | Add extra protection against mistakes |
| `cp` | `cp -iv` | Add extra protection against mistakes |
| `mv` | `mv -i` | Add extra protection against mistakes |

### File permissions

| Alias | Replacement | Description |
|-------|-------------|---------------------------------------------|
| `ax` | `chmod a+x` | Make file executable |
| `chx` | `chmod 755` | Give a file execute permissions |
| `chr` | `chmod 644` | Give a file just read and write permissions |

### Key-management

| Alias | Replacement | Description |
|---------------|-----------------------------------------|-----------------------------------------------------------------|
| `genpub` | `ssh-keygen -t rsa -b 4096` | Generate public-keypair |
| `spubkey` | `cat ~/.ssh/id_rsa.pub` | Show public key |
| `showpubkey` | `spubkey` | Show public key |
| `cpubkey` | `spubkey &#124; xclip -selection clipboard` | Copy public key to clipboard *(requires xclip to be installed)* |
| `copypubkey` | `cpubkey` | Copy public key to clipboard *(requires xclip to be installed)* |
| `sprivkey` | `cat ~/.ssh/id_rsa` | Show private key |
| `showprivkey` | `sprivkey` | Show private key |
| `cprivkey` | `sprivkey &#124; xclip -selection clipboard` | Copy public key to clipboard *(requires xclip to be installed)* |
| `copyprivkey` | `cprivkey` | Copy public key to clipboard *(requires xclip to be installed)* |
