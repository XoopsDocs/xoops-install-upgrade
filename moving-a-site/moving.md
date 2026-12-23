# Move a site

You move a site when you change the host or the domain, when a site from your own computer goes online, or when you make a copy to test an upgrade.

A XOOPS site consists of files and a database. You copy both, and then adapt paths, address and database in two files and in the database itself.

## 1. Prepare the new server

You need the same as for a [new installation](../installation/preparations/README.md): web space, a database and its user. Use the same PHP version as on the old server, if possible, and change it later.

Do **not** run the installer.

## 2. Copy the files

1. Turn the site off, so that nothing changes while you copy.
2. Under **System → Maintenance**, clear the caches.
3. Download the web root, `xoops_data` and `xoops_lib` completely, including `xoops_lib/vendor`.

If the folders `smarty_cache`, `smarty_compile` and `xoops_cache` in `xoops_data/caches` still hold files, delete them from your copy. Keep `index.php`, `index.html` and `.htaccess`.

## 3. Adapt two files

Write down the old and the new values. You need them again in step 5.

**`mainfile.php`:**

| Constant | Example: old | Example: new |
| :--- | :--- | :--- |
| `XOOPS_ROOT_PATH` | `C:/wamp64/www/mysite` | `/home/you/public_html` |
| `XOOPS_PATH` | `C:/wamp64/www/mysite/xoops_lib` | `/home/you/xoops_lib` |
| `XOOPS_VAR_PATH` | `C:/wamp64/www/mysite/xoops_data` | `/home/you/xoops_data` |
| `XOOPS_URL` | `http://localhost/mysite` | `https://example.com` |
| `XOOPS_COOKIE_DOMAIN` | `localhost` | `example.com`, or empty |

**`data/secure.php` in `xoops_data`:** `XOOPS_DB_HOST`, `XOOPS_DB_USER`, `XOOPS_DB_PASS` and `XOOPS_DB_NAME`. Keep `XOOPS_DB_PREFIX` as it is.

Themes and menus can also contain the old address. Search all files for it with your editor.

Then upload everything to the new server.

## 4. Copy the database

1. On the old server, open phpMyAdmin, choose the database and select **Export**.

   ![Export in phpMyAdmin](../.gitbook/assets/phpmyadmin-export-01.png)

   If other programs use the same database, choose the custom method and select only the tables with the prefix of your site.

2. On the new server, choose the empty database and select **Import**.

If the file is too large for the import, pack it as `.zip` or `.gz`, or ask your host to import it.

## 5. Replace the old address in the database

Articles and settings can contain the old address and the old path. **Do not simply replace them in the SQL file with a text editor.** Some settings store the length of a text, and they break when the length changes.

Use a tool that knows this, such as [Search Replace DB for XOOPS](https://github.com/geekwright/srdb):

1. Install it as described there, in a folder with a name that is hard to guess.
2. Enter the old and the new address. Start with the dry run, which only shows what would change.

   ![Search and replace](../.gitbook/assets/srdb-01.png)

3. If the list looks right, start the live run.

   ![The list of changes](../.gitbook/assets/srdb-02.png)

4. Do the same with the old and the new path of the web root.
5. **Delete the tool from the server at once.** Anyone who finds it can change your whole database.

## 6. Check the site

* Open the new site and sign in. If you are signed out again at once, check `XOOPS_URL` and `XOOPS_COOKIE_DOMAIN`.
* Look at articles with images, send a test e-mail, and try the search.
* Keys for services such as reCAPTCHA or maps are often valid for one domain only. Add the new domain there.
* Make `mainfile.php` read-only, and turn the site on.

**Is it a copy for testing?** Leave it turned off or protect it with a password on the web server. Otherwise search engines find it, and it may send e-mail to your real users.
