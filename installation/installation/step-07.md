# Save the configuration

The wizard writes your answers to two files: `mainfile.php` in the web root and `data/secure.php` in your `xoops_data` folder. Then it shows what it saved.

![The settings are saved](../../.gitbook/assets/installer-07.png)

You do not have to change these files. What they contain, and which other files the wizard creates, is described in [Files the installer writes](../../reference/files.md).

## If the files cannot be written

![The files cannot be written](../../.gitbook/assets/installer-07-errors.png)

The message names the user and the group of the web server, and those of the folder. The wizard goes on when one of these is true:

* the folder belongs to the user of the web server, and this user may write to it
* the folder belongs to the group of the web server, and this group may write to it
* the file exists already, and the web server may write to it

So a folder that everybody may write to (`777`) is not enough. Give it to the group of the web server instead, as described under [Paths](step-04.md), and select **Continue** again.

**Permissions look right, but it still fails:** the server may use [SELinux](../specialtopics.md).
