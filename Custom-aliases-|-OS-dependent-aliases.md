## Overview

* [Linux](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-dependent-aliases#linux)
* [MacOS](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-OS-dependent-aliases#macos)

## Linux

| Alias     | Replacement                                         | Description                                     |
|-----------|-----------------------------------------------------|-------------------------------------------------|
| `apt-get` | `sudo apt-get`                                      | Simple enforcement of sudo when doing `apt-get` |
| `updatey` | `sudo apt-get -y update`                            | Update with sudo and automatically select "yes" |
| `update`  | `sudo apt-get -y update && sudo apt-get -y upgrade` | Update on one command                           |
| `remove`  | `sudo apt-get --purge remove`                       | Uninstall packages including their data         |

## MacOS

| Alias    | Replacement               | Description        |
|----------|---------------------------|--------------------|
| `chrome` | `open -a "Google Chrome"` | open google chrome |