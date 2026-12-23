# Save the configuration

The wizard writes your answers to two files: `mainfile.php` in the web root and `data/secure.php` in your `xoops_data` folder. Then it shows what it saved.

![The settings are saved](../../.gitbook/assets/installer-07.png)

You do not have to change these files. What they contain, and which other files the wizard creates, is described in [Files the installer writes](../../reference/files.md).

## If the files cannot be written

![The files cannot be written](../../.gitbook/assets/installer-07-errors.png)

The web server is not allowed to write to one of the folders. The message names the user and the group of the web server and those of the folder.

If both belong to different users, let the group of the web server write to the folder. On Debian and Ubuntu this group is usually `www-data`:

```text
chgrp -R www-data xoops_data uploads
chmod -R g+w xoops_data uploads
```

**mainfile.php cannot be created:** You do not need to make the whole web root writable. Copy `extras/mainfile.php` to the web root and allow writing to this one file:

```text
chgrp www-data mainfile.php
chmod g+w mainfile.php
```

The folder `extras` is in the release package, next to `htdocs`.

> **XOOPS 2.8:** The packages of Alpha 1 do not include it. You find the file in the [source code](https://github.com/XOOPS/xoops/tree/2.8.x/extras).

Then select **Retry**. **Use Anyway** skips the check; use it when you know that writing works.

**Permissions look right, but it still fails:** the server may use [SELinux](../specialtopics.md).
