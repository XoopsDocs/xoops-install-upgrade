# Download and upload

## Download

Open the [releases page](https://github.com/XOOPS/xoops/releases) and download the package of the current version. For 2.7.5 it is `XoopsCore27-2.7.5.zip`.

**Do not use the "Source code" archives** that GitHub adds to each release. The PHP libraries can be missing there.

> **XOOPS 2.8:** There are two packages. Take the one *without* `upgrade` in its name for a new site.

Unpack the file on your computer.

![The unpacked package](../../.gitbook/assets/zip-on-windows10.png)

You need the folder `htdocs`. The folder `upgrade` is only for existing sites.

## Upload

In this example, the web root is `public_html`, and the two special folders go next to it:

```text
/home/you/
├── public_html/     ← the contents of htdocs, without the two folders below
├── xoops_data/
└── xoops_lib/
```

1. Create the folders for `xoops_data` and `xoops_lib` where you decided to put them, and upload their contents.

   ![Create the folder](../../.gitbook/assets/filezilla-02-private.png)

   ![Upload xoops\_data and xoops\_lib](../../.gitbook/assets/filezilla-03-data-lib.png)

2. Upload everything else **in** `htdocs` to the web root. Upload the contents, not the folder `htdocs` itself.

   ![Upload the other files](../../.gitbook/assets/filezilla-03-xoops.png)

`xoops_lib/vendor` has thousands of small files, so this takes a while with FTP. Do not leave any of them out. If your host has a file manager that can unpack archives, upload the ZIP file and unpack it there; that is much faster. Then move the folders to their places.

## Check the write permissions

The [requirements](../requirements.md#folders-that-must-be-writable) list the folders that the web server must be able to write to. The installer checks most of them and tells you what to change. In many FTP programs, you change permissions with a right-click on the folder; `775` is usually right for folders.
