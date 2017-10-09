## Overview

* [Linux](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-dependent-aliases#linux)
* [MacOS](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-dependent-aliases#macos)

## Linux

| Alias                | Replacement                                                    | Description                                                |
|----------------------|----------------------------------------------------------------|------------------------------------------------------------|
| <code>apt-get</code> | <code>sudo apt-get</code>                                      | Simple enforcement of sudo when doing <code>apt-get</code> |
| <code>updatey</code> | <code>sudo apt-get -y update</code>                            | Update with sudo and automatically select "yes"            |
| <code>update</code>  | <code>sudo apt-get -y update && sudo apt-get -y upgrade</code> | Update on one command                                      |
| <code>remove</code>  | <code>sudo apt-get --purge remove</code>                       | Uninstall packages including their data                    |

## MacOS

| Alias               | Replacement                          | Description        |
|---------------------|--------------------------------------|--------------------|
| <code>chrome</code> | <code>open -a "Google Chrome"</code> | Open google chrome |