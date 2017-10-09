## Overview

* [Shell/Terminal](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#shellterminal)
* [Conversions](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#conversions)
* [Web-related](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#web-related)
* [Databases](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#databases)
* [Navigation](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#navigation)
* [List files/directories](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#list-filesdirectories)
* [File/directory manipulation](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#filedirectory-manipulation)
* [Archives](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#archives)
* [Utilities](https://github.com/manuelbachl/OS-Config/wiki/Custom-aliases-%7C-Functions#utilities)

### Shell/Terminal

| Alias           | Parameters | Usage           | Description                                     |
|-----------------|------------|-----------------|-------------------------------------------------|
| <code>hr</code> |            | <code>hr</code> | Print a separator line, as wide as the terminal |

### Conversions

| Alias                  | Parameters | Usage                                                      | Description                                    |
|------------------------|------------|------------------------------------------------------------|------------------------------------------------|
| <code>urlencode</code> | string     | <code>urlencode "I'm a test text"</code>                   | Urlencode text                                 |
| <code>zurl</code>      | url        | <code>zurl https://github.com/manuelbachl/OS-Config</code> | Create short urls via http://goo.gl using curl |

### Web-related

| Alias                  | Parameters            | Usage                       | Description                                                                  |
|------------------------|-----------------------|-----------------------------|------------------------------------------------------------------------------|
| <code>whoisport</code> | Portnumber            | <code>whoisport 8080</code> | Find what is using a particular port                                         |
| <code>myip</code>      | -4 or -6 _(optional)_ | <code>myip -4</code>        | Get public ip (<code>-4</code>: IPv4, <code>-6</code>: IPv6, default: both)  |
| <code>ipinfo</code>    | -4 or -6 _(optional)_ | <code>ipinfo -4</code>      | Get public ip (</code>-4</code>: IPv4, <code>-6</code>: IPv6, default: both) |

### Databases

| Alias                     | Parameters             | Usage                                       | Description                  |
|---------------------------|------------------------|---------------------------------------------|------------------------------|
| <code>mysql-import</code> | databasename, SQL-file | <code>mysql-import database dump.sql</code> | Short-hand mysql dump import |

### Navigation

| Alias            | Parameters | Usage                   | Description                                                 |
|------------------|------------|-------------------------|-------------------------------------------------------------|
| <code>cls</code> | directory  | <code>cls ~/.ssh</code> | <code>cd</code> into directory and list contents            |
| <code>cll</code> | directory  | <code>cll ~/.ssh</code> | <code>cd</code> into directory and list contents (detailed) |

### List files/directories

| Alias            | Parameters | Usage            | Description                    |
|------------------|------------|------------------|--------------------------------|
| <code>sbs</code> |            | <code>sbs</code> | Sort directory content by size |

### File/directory manipulation

| Alias                 | Parameters                    | Usage                                 | Description                                                                                                                 |
|-----------------------|-------------------------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| <code>mcd</code>      | directory                     | <code>mcd level1/level2/level3</code> | Create directory and <code>cd</code> into it, also creates parent directories                                               |
| <code>backup</code>   | filename, ending _(optional)_ | <code>backup index.html bkp</code>    | Make backup of file. If no ending is set, current date will be added to filename                                            |
| <code>lastmod</code>  | directory _(optional)_        | <code>lastmod ~/</code>               | Print the last ten modified files in the specified directory. If no directory is set, the current working directory is used |
| <code>copyfile</code> | filename                      | <code>copyfile index.html</code>      | Copy a file to the clipboard from the command line *(requires xclip to be installed)*                                       |

### Archives

| Alias                | Parameters  | Usage                              | Description                 |
|----------------------|-------------|------------------------------------|-----------------------------|
| <code>extract</code> | archivename | <code>extract master.tar.gz</code> | Extract any kind of archive |

### Utilities

| Alias                 | Parameters          | Usage                                 | Description                                                                                      |
|-----------------------|---------------------|---------------------------------------|--------------------------------------------------------------------------------------------------|
| <code>passgen</code>  | length _(optional)_ | <code>passgen 16</code>               | Generate strong password with given length. If no length is set, the password will have 20 chars |
| <code>genpass</code>  | length _(optional)_ | <code>genpass 16</code>               | Generate strong password with given length. If no length is set, the password will have 20 chars |
| <code>myuptime</code> |                     | <code>myuptime</code>                 | Shows uptime using a shorter formula                                                             |
| <code>google</code>   | searchterm          | <code>google "current weather"</code> | Google for specified term in default browser                                                     |
