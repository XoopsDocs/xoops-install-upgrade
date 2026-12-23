# Paths

XOOPS needs to know where its files are and at which address the site is reached. The wizard fills in what it can find out. Check it, correct it where necessary, and select **Continue**.

![Paths](../../.gitbook/assets/installer-04-02.png)

## Physical paths

Enter all paths **without** a slash at the end.

| Field | What to enter |
| :--- | :--- |
| XOOPS documents root physical path | The web root, where you uploaded the contents of `htdocs` |
| XOOPS data files directory | Your `xoops_data` folder, with its new name and place if you changed them |
| XOOPS library directory | Your `xoops_lib` folder, in the same way |

## Web locations

**Website location \(URL\)** is the address of your site. XOOPS uses it for all links, so take care with `https://` and `www`.

**Cookie Domain for the Website** decides where a sign-in is valid:

* empty: only for this address. This is right for most sites.
* `www.example.com`: only for this host name
* `example.com`: also for other sites below it, such as `blog.example.com`

## If the wizard reports a problem

**A path is not found.** Check the spelling. On hosting accounts, the full path often starts with `/home/` and your account name.

![A path is not found](../../.gitbook/assets/installer-04-01.png)

**The library folder is not accepted.** The wizard looks for the file `vendor/autoload.php` in it. If it is missing, the upload is not complete, or you used a "Source code" archive. Upload `xoops_lib` again from the [release package](../preparations/download-and-upload.md).

**A file or folder is not writable.** The wizard lists it with "is NOT writable" and stays on this page until that is solved.

![mainfile.php is not writable](../../.gitbook/assets/installer-04-03.png)

On many hosting accounts, the web server works with your own user name and may write everywhere. If not, change the permissions with your FTP program, or on the command line. On Debian and Ubuntu, the group of the web server is usually `www-data`:

```text
chgrp -R www-data xoops_data public_html/uploads
chmod -R g+w xoops_data public_html/uploads
```

**mainfile.php is not writable:** this file does not exist yet, and the web server may not create it. You do not need to make the whole web root writable. Copy `extras/mainfile.php` to the web root and allow writing to this one file:

```text
chgrp www-data public_html/mainfile.php
chmod g+w public_html/mainfile.php
```

The folder `extras` is in the release package, next to `htdocs`.

> **XOOPS 2.8:** If your package does not include it, you find the file in the [source code](https://github.com/XOOPS/xoops/tree/2.8.x/extras).

Then select **Continue** again.
