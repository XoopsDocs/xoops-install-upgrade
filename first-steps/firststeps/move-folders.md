# Move xoops\_data and xoops\_lib

Did you leave both folders in the web root during the installation? You can move them at any time. [Why this is useful](../../installation/preparations/README.md#decide-where-to-put-xoops_data-and-xoops_lib)

In this example, the web root is `/home/you/public_html`.

1. Make a copy of `mainfile.php` and turn the site off in the preferences.
2. Move both folders with your FTP program or the file manager, for example to `/home/you/`. You can rename them.
3. Open `mainfile.php` in a text editor. If it is read-only, allow writing first. Change these two lines:

   ```php
   // Physical path to the XOOPS library directory WITHOUT trailing slash
   define('XOOPS_PATH', '/home/you/xoops_lib');
   // Physical path to the XOOPS datafiles (writable) directory WITHOUT trailing slash
   define('XOOPS_VAR_PATH', '/home/you/xoops_data');
   ```

   Leave `XOOPS_TRUST_PATH` as it is. It always has the same value as `XOOPS_PATH`.

4. Upload the file and make it read-only again.
5. Open the site. If it works, turn it on again.

If the page stays empty or shows an error, one of the paths is wrong. Put the old `mainfile.php` and the folders back, and compare the paths.

**Remember this for upgrades:** new files for `xoops_data` and `xoops_lib` go to the moved folders, not to the web root.
