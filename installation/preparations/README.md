# Prepare the installation

## Checklist

* [ ] A hosting account that meets the [requirements](../requirements.md), and a domain
* [ ] The name of the database, its user, the password and the server name
* [ ] An e-mail address for the administrator
* [ ] A way to copy files to the server: FTP, SFTP or the file manager of your host
* [ ] A decision about the two special folders, see below

## Decide where to put xoops\_data and xoops\_lib

The `htdocs` folder of the XOOPS package holds two special folders:

* `xoops_data` holds the database password, settings and cached pages.
* `xoops_lib` holds program libraries.

A browser never needs to open anything in them. Put both **outside the web root**, the folder that your domain points to \(often `public_html`, `www` or `htdocs`\). Then a mistake in the server configuration cannot show their contents to visitors.

![Folders outside the web root](../../.gitbook/assets/dir-structure-1.png)

If your host does not allow this, leave them in the web root, but give them names that are hard to guess:

![Folders inside the web root](../../.gitbook/assets/dir-structure-2.png)

You can also move them [later](../../first-steps/firststeps/move-folders.md).

> On Apache, a file `.htaccess` in both folders blocks access from the web. NGINX and IIS ignore that file, so on these servers the folders belong outside the web root, or you block them in the server configuration.

## Test PHP on the server

This is optional and takes two minutes. It shows whether PHP works at all, and with which version and extensions.

1. Create a file `info.php` with this one line:

   ```php
   <?php phpinfo();
   ```

2. Upload it to the web root and open it in the browser, for example `https://example.com/info.php`. You see a page like this:

   ![phpinfo\(\) example](../../.gitbook/assets/php-info.png)

3. Delete the file. It shows details of your server that visitors should not see.

Some hosts switch this function off and show a message instead. If you see the PHP line itself or an empty page, ask your host; XOOPS would not run either.
