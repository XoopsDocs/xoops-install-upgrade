# Back up and copy the files

## Turn the site off

In the preferences of the System module, under **General Settings**, set **Turn your site off?** to **Yes**. Visitors then see this message, and nobody changes data during the upgrade:

![The site is turned off](../../.gitbook/assets/mobile-site-closed.png)

## Back up

You need both parts. A backup of the files alone does not bring the site back after the database has changed.

* **Files:** the web root, `xoops_data` and `xoops_lib`. Download them with FTP, or use the backup function of your host.
* **Database:** in phpMyAdmin, choose your database and then **Export**. The quick method in SQL format is right for most sites.

![Export in phpMyAdmin](../../.gitbook/assets/phpmyadmin-export-01.png)

Under **System → Maintenance** you can clear the caches first. That makes the backup smaller.

Check that the backup is complete before you go on: the SQL file is not empty, and it ends with a complete line.

## Copy the new files

Download and unpack the [new version](../../installation/preparations/download-and-upload.md).

> **XOOPS 2.8:** Take the package with `upgrade` in its name. It has no folder `install`.

1. **Replace `vendor`.** In your `xoops_lib` folder, move the old folder `vendor` to a place outside the web root. Then upload the new one from `htdocs/xoops_lib`. Do not copy it over the old one: files that were removed for security reasons would stay there. Coming from 2.5, there is no such folder yet; just upload the new one.
2. **Copy the rest of `htdocs/xoops_lib`** over your `xoops_lib`. Do not delete the folder itself; it also holds parts of your modules.
3. **Copy `htdocs/xoops_data`** over your `xoops_data`. Your settings stay, because the package contains only templates for them.
4. **Copy everything else in `htdocs`** over the web root, but **not the folder `install`**.
5. **Copy the folder `upgrade`** from the package to the web root.

**Did you move `xoops_data` and `xoops_lib`?** Then the new files go to the moved folders. The lines `XOOPS_PATH` and `XOOPS_VAR_PATH` in `mainfile.php` show where they are. Do not create a second pair in the web root.

## Files that you changed yourself

The new files replace the old ones. If you changed files of XOOPS, keep your versions and compare them afterwards. These are the usual places:

* a theme that comes with XOOPS, if you changed it without renaming it
* `class/textsanitizer`, `class/captcha` and `class/xoopseditor`
* a copy of `extras/login.php`. Replace it with the new file; an old copy skips the two-factor sign-in.

`mainfile.php`, `uploads` and everything in `xoops_data/configs` stay as they are.

Next: [Preflight check](preflight.md)
