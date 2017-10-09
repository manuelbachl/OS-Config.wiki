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

| Alias               | Replacement                  | Description                   |
|---------------------|------------------------------|-------------------------------|
| <code>n</code>      | <code>nano</code>            | Shortcut for nano             |
| <code>edit</code>   | <code>nano</code>            | Shortcut for nano             |
| <code>sn</code>     | <code>sudo nano</code>       | Shortcut for nano with sudo   |
| <code>sedit</code>  | <code>sudo nano</code>       | Shortcut for nano with sudo   |
| <code>zshrc</code>  | <code>sedit ~/.zshrc</code>  | Edit .zshrc                   |
| <code>bashrc</code> | <code>sedit ~/.bashrc</code> | Edit .bashrc                  |
| <code>src</code>    | <code>source ~/.zshrc</code> | Reload your zsh config        |
| <code>reload</code> | <code>source ~/.zshrc</code> | Reload your zsh config        |
| <code>c</code>      | <code>clear</code>           | Clear terminal                |
| <code>h</code>      | <code>history</code>         | Show history                  |
| <code>q</code>      | <code>exit</code>            | Aliases for <code>exit</code> |
| <code>quit</code>   | <code>exit</code>            | Aliases for <code>exit</code> |

### System-related

| Alias               | Replacement              | Description                               |
|---------------------|--------------------------|-------------------------------------------|
| <code>df</code>     | <code>df -h</code>       | Show human readable disk space statistics |
| <code>reboot</code> | <code>sudo reboot</code> | Force sudo on <code>reboot</code>         |

### Web-related

| Alias                 | Replacement                     | Description                                                  |
|-----------------------|---------------------------------|--------------------------------------------------------------|
| <code>ping</code>     | <code>ping -c 5</code>          | Stop after sending count ECHO_REQUEST packets                |
| <code>fastping</code> | <code>ping -c 10 -s.2</code>    | Do not wait interval 1 second on ping                        |
| <code>header</code>   | <code>curl -I</code>            | Get web server headers                                       |
| <code>headerc</code>  | <code>curl -I --compress</code> | Find out if remote server supports gzip / mod_deflate or not |
| <code>wget</code>     | <code>wget -c</code>            | Resume wget by default                                       |
| <code>ports</code>    | <code>netstat -tulanp</code>    | Show all used ports                                          |

### Navigation

| Alias                  | Replacement                                        | Description                                                                            |
|------------------------|----------------------------------------------------|----------------------------------------------------------------------------------------|
| <code>home</code>      | <code>cd $HOME</code>                              | Go to users home directory                                                             |
| <code>cd..</code>      | <code>cd ..</code>                                 | Get rid of command not found                                                           |
| <code>...</code>       | <code>../../..</code>                              | Move 3 levels up                                                                       |
| <code>....</code>      | <code>../../../..</code>                           | Move 4 levels up                                                                       |
| <code>.....</code>     | <code>../../../../..</code>                        | Move 5 levels up                                                                       |
| <code>......</code>    | <code>../../../../../..</code>                     | Move 6 levels up                                                                       |
| <code>.......</code>   | <code>../../../../../../..</code>                  | Move 7 levels up                                                                       |
| <code>........</code>  | <code>../../../../../../../..</code>               | Move 8 levels up                                                                       |
| <code>.........</code> | <code>../../../../../../../../..</code>            | Move 9 levels up                                                                       |
| <code>.2</code>        | <code>../..</code>                                 | Move 2 levels up                                                                       |
| <code>.3</code>        | <code>../../..</code>                              | Move 3 levels up                                                                       |
| <code>.4</code>        | <code>../../../..</code>                           | Move 4 levels up                                                                       |
| <code>.5</code>        | <code>../../../../..</code>                        | Move 5 levels up                                                                       |
| <code>.6</code>        | <code>../../../../../..</code>                     | Move 6 levels up                                                                       |
| <code>.7</code>        | <code>../../../../../../..</code>                  | Move 7 levels up                                                                       |
| <code>.8</code>        | <code>../../../../../../../..</code>               | Move 8 levels up                                                                       |
| <code>.9</code>        | <code>../../../../../../../../..</code>            | Move 9 levels up                                                                       |
| <code>cpwd</code>      | <code>pwd &#124; xclip -selection clipboard</code> | Copy the current working directory to the clipboard *(requires xclip to be installed)* |

### List files/directories

| Alias             | Replacement                                                                                                      | Description                                                  |
|-------------------|------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| <code>ll</code>   | <code>ls -la</code>                                                                                              | Use a long listing format                                    |
| <code>lh</code>   | <code>ls -lahXG</code>                                                                                           | Use a long listing format but human readable                 |
| <code>l.</code>   | <code>ls -lad .* --color=auto</code>                                                                             | Show hidden files                                            |
| <code>lsa</code>  | <code>ls -lAhF --group-directories-first</code>                                                                  | Group directories first                                      |
| <code>tree</code> | <code>ls -R &#124; grep ":$" &#124; sed -e 's/:$//' -e 's/[^-][^\/]*\//--/g' -e 's/^/,/' -e 's/-/&#124;/'</code> | Display the directory structure recursively in a tree format |

### File/directory manipulation

| Alias              | Replacement            | Description                           |
|--------------------|------------------------|---------------------------------------|
| <code>mkdir</code> | <code>mkdir -pv</code> | Create parent directories on demand   |
| <code>rm</code>    | <code>rm -I</code>     | Add extra protection against mistakes |
| <code>rmr</code>   | <code>rm -rI</code>    | Add extra protection against mistakes |
| <code>rmrf</code>  | <code>rm -rfI</code>   | Add extra protection against mistakes |
| <code>cp</code>    | <code>cp -iv</code>    | Add extra protection against mistakes |
| <code>mv</code>    | <code>mv -i</code>     | Add extra protection against mistakes |

### File permissions

| Alias            | Replacement            | Description                                 |
|------------------|------------------------|---------------------------------------------|
| <code>ax</code>  | <code>chmod a+x</code> | Make file executable                        |
| <code>chx</code> | <code>chmod 755</code> | Give a file execute permissions             |
| <code>chr</code> | <code>chmod 644</code> | Give a file just read and write permissions |

### Key-management

| Alias                    | Replacement                                             | Description                                                     |
|--------------------------|---------------------------------------------------------|-----------------------------------------------------------------|
| <code>genpub</code>      | <code>ssh-keygen -t rsa -b 4096</code>                  | Generate public-keypair                                         |
| <code>spubkey</code>     | <code>cat ~/.ssh/id_rsa.pub</code>                      | Show public key                                                 |
| <code>showpubkey</code>  | <code>spubkey</code>                                    | Show public key                                                 |
| <code>cpubkey</code>     | <code>spubkey &#124; xclip -selection clipboard</code>  | Copy public key to clipboard *(requires xclip to be installed)* |
| <code>copypubkey</code>  | <code>cpubkey</code>                                    | Copy public key to clipboard *(requires xclip to be installed)* |
| <code>sprivkey</code>    | <code>cat ~/.ssh/id_rsa</code>                          | Show private key                                                |
| <code>showprivkey</code> | <code>sprivkey</code>                                   | Show private key                                                |
| <code>cprivkey</code>    | <code>sprivkey &#124; xclip -selection clipboard</code> | Copy public key to clipboard *(requires xclip to be installed)* |
| <code>copyprivkey</code> | <code>cprivkey</code>                                   | Copy public key to clipboard *(requires xclip to be installed)* |
