# Tools

Some programs that have proved useful. You do not need all of them.

## Copy files to the server

| Program | For | System |
| :--- | :--- | :--- |
| [FileZilla](https://filezilla-project.org/) | FTP and SFTP; used in the pictures of this guide | Windows, macOS, Linux |
| [WinSCP](https://winscp.net/) | FTP, SFTP and SCP | Windows |

Use SFTP or FTP with TLS if your host offers it. Plain FTP sends your password unencrypted.

## Edit files

| Program | For | System |
| :--- | :--- | :--- |
| [Notepad++](https://notepad-plus-plus.org/) | Small changes to settings and templates | Windows |
| [Visual Studio Code](https://code.visualstudio.com/) | Themes and modules | Windows, macOS, Linux |
| [PhpStorm](https://www.jetbrains.com/phpstorm/) | Developing modules; JetBrains supports XOOPS with free licenses | Windows, macOS, Linux |
| [Meld](https://meldmerge.org/) | Comparing files and folders, for example after an upgrade | Windows, Linux |

Save files as UTF-8 **without** BOM. A BOM is an invisible mark at the beginning of the file, and it causes errors that are hard to find.

## Database

| Program | For |
| :--- | :--- |
| [phpMyAdmin](https://www.phpmyadmin.net/) | Backup, import, looking at tables. Most hosts have it installed. |
| [Search Replace DB for XOOPS](https://github.com/geekwright/srdb) | Changing the address when you [move a site](../moving-a-site/moving.md) |

## XOOPS on your own computer

| Program | System |
| :--- | :--- |
| [WampServer](https://wampserver.aviatechno.net/) | Windows |
| [XAMPP](https://www.apachefriends.org/) | Windows, macOS, Linux |
| [Docker](https://www.docker.com/) | Windows, macOS, Linux; for developers who want to choose each version |

Check the PHP version of the package against the [requirements](../installation/requirements.md).
