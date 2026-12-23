# Requirements

| | XOOPS 2.7 | XOOPS 2.8 |
| :--- | :--- | :--- |
| PHP | 8.2 or higher, 8.4 recommended; 2.7.5 runs on 8.2 to 8.6 | 8.4 or higher |
| Database | MySQL 5.7 or higher, 8.4 recommended, or a compatible MariaDB | the same |
| Web server | Apache, NGINX, LiteSpeed or another one that runs PHP | the same |

You can try XOOPS on your own computer first. On Windows, a package such as WampServer has everything you need. See [Tools](../tools/tools.md).

## PHP extensions

The installer stops if one of these is missing:

* `mysqli`: the database
* `session`: signing in
* `pcre`: text patterns
* `filter`: checking input
* `fileinfo`: checking uploaded files

The PHP setting `file_uploads` must be **On**.

These are recommended. XOOPS installs without them, but some functions need them:

* `mbstring`, `intl`, `iconv`: texts in all languages
* `gd`, `exif`: images
* `curl`: PDF files, feeds and requests to other services
* `xml`, `zlib`: feeds and compression
* `sodium`: two-factor sign-in. The installer and the upgrade show whether it is available.

> **XOOPS 2.8:** The installer can download language packs. That needs `curl` and `zip`.

## Database

You need a database, and a user with all privileges on it. If the user may create databases, the installer can create it for you.

## Folders that must be writable

The web server must be able to write to:

* `uploads/` and the folders `avatars`, `files`, `images`, `ranks` and `smilies` in it
* `xoops_data/` and everything in it
* `mainfile.php`, only during the installation

On most hosting accounts this is already the case after the upload.

## E-mail

XOOPS sends e-mail, for example when someone registers or forgets a password. Use an address with the same domain as your site; messages from other domains are often treated as spam.

## Special cases

Does your server use SELinux? See [SELinux](specialtopics.md).
