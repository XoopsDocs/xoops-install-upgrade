# Problems

## A page is empty or shows template errors

1. Clear the folder `caches/smarty_compile` in `xoops_data`. Delete everything except `index.php`, `index.html` and `.htaccess`.
2. Choose a theme that comes with XOOPS, such as `xbootstrap5`. If the error is gone, it is in your theme.
3. Run the [preflight check](preflight.md) again. For this, the folder `upgrade` must be in the web root.
4. If only the pages of one module fail, update this module, or deactivate it until there is a new version.

Can you not reach the administration area? In phpMyAdmin, open the table `config` \(with the prefix of your site\), and set the value of `theme_set` to `xbootstrap5`.

## See the error message

Turn on the debug mode under **General Settings**. For the upgrade wizard, add `?debug=1` to its address:

```text
https://example.com/upgrade/?debug=1
```

Also look at the error log of PHP in your hosting account.

## The wizard cannot write a file

![A file is not writable](../../.gitbook/assets/upgrade-03-make-writable.png)

Allow writing to the file, for example with your FTP program, and reload the page. Make `mainfile.php` read-only again afterwards.

![Change the permissions](../../.gitbook/assets/upgrade-04-change-permissions.png)

## Finish cannot be selected

The wizard found a folder in `upgrade` that it cannot read. Compare the folders it names with those in the package:

* A folder that is not in the package is left over from an earlier upgrade. Move it out of the web root.
* A folder that is in the package was not uploaded completely. Upload it again.

Then reload the page.

## The upgrade folder is not renamed

This happens on some Windows servers. The upgrade itself is complete. Delete the folder `upgrade` yourself.

## A class or a file is not found

Usually the folder `vendor` in `xoops_lib` is not complete, or the new files went to the wrong `xoops_lib`. Compare the place with `XOOPS_PATH` in `mainfile.php`, and upload `vendor` again.

## Protector locks you out

A temporary block ends by itself. Another administrator can also remove your address in **Protector → Protect Center**.

If nobody can sign in, look in the folder `protector` in `xoops_data`. Both files below end with the same six characters:

| File | Contents |
| :--- | :--- |
| `badips…` | Blocked addresses |
| `group1ips…` | The only addresses from which administrators may sign in |

Block the site for others on the web server first, because this lifts the protection. Copy the file to a safe place, rename it, sign in, and enter the list again in Protect Center. Add your own address if you use the second list.

## Back to the old version

Restore **files and database together** from the backup. Old files do not work reliably with a database that has been upgraded.
