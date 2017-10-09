## Overview

* [Shell/Terminal](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#shellterminal)
* [Conversions](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#conversions)
* [Web-related](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#web-related)
* [Databases](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#databases)
* [Navigation](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#navigation)
* [List files/directories](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#list-filesdirectories)
* [File/directory manipulaion](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#filedirectory-manipulaion)
* [Archives](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#archives)
* [Utilities](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#utilities)

### Shell/Terminal

| Alias | Parameters | Usage | Description |
|-------|------------|-------|-------------------------------------------------|
| `hr` |  | `hr` | Print a separator line, as wide as the terminal |

### Conversions

| Alias | Parameters | Usage | Description |
|-------------|------------|-------------------------------------------------|------------------------------------------------|
| `urlencode` | string | `urlencode "I'm a test text"` | Urlencode text |
| `zurl` | url | `zurl https://github.com/manuelbachl/OS-Config` | Create short urls via http://goo.gl using curl |

### Web-related

| Alias | Parameters | Usage | Description |
|-------------|-----------------------|------------------|---------------------------------------------------|
| `whoisport` | Portnumber | `whoisport 8080` | Find what is using a particular port |
| `myip` | -4 or -6 _(optional)_ | `myip -4` | Get public ip (`-4`: IPv4, `-4`: IPv6, default: both) |
| `ipinfo` | -4 or -6 _(optional)_ | `ipinfo -4` | Get public ip (`-4`: IPv4, `-4`: IPv6, default: both) |

### Databases

| Alias | Parameters | Usage | Description |
|----------------|------------------------|-------------------------------------|------------------------------|
| `mysql-import` | databasename, SQL-file | `mysql-import {DB-NAME} {SQL-FILE}` | Short-hand mysql dump import |

### Navigation

| Alias | Parameters | Usage | Description |
|-------|------------|--------------|--------------------------------------------------|
| `cls` | directory | `cls ~/.ssh` | `cd` into directory and list contents |
| `cll` | directory | `cll ~/.ssh` |  (detailed)`cd` into directory and list contents |

### List files/directories

| Alias | Parameters | Usage | Description |
|-------|------------|-------|--------------------------------|
| `sbs` |  | `sbs` | Sort directory content by size |

### File/directory manipulaion

| Alias | Parameters | Usage | Description |
|------------|-------------------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `mcd` | directory | `mcd level1/level2/level3` | Create directory and `cd` into it, also creates parent directories |
| `backup` | filename, ending _(optional)_ | `backup index.html bkp` | Make backup of file. If no ending is set, current date will be added to filename |
| `lastmod` | directory _(optional)_ | `lastmod ~/` | Print the last ten modified files in the specified directory. If no directory is set, the current working directory is used |
| `copyfile` | filename | `copyfile index.html` | Copy a file to the clipboard from the command line *(requires xclip to be installed)* |

### Archives

| Alias | Parameters | Usage | Description |
|-----------|-------------|-------------------------|-----------------------------|
| `extract` | archivename | `extract master.tar.gz` | Extract any kind of archive |

### Utilities

| Alias | Parameters | Usage | Description |
|------------|---------------------|----------------------------|--------------------------------------------------------------------------------------------------|
| `passgen` | length _(optional)_ | `passgen 16` | Generate strong password with given length. If no length is set, the password will have 20 chars |
| `genpass` | length _(optional)_ | `genpass 16` | Generate strong password with given length. If no length is set, the password will have 20 chars |
| `myuptime` |  | `myuptime` | Shows uptime using a shorter formula |
| `google` | searchterm | `google "current weather"` | Google for specified term in default browser |
