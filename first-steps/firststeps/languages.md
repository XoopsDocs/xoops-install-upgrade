# Add a language

XOOPS comes in English. Language packs for 37 other languages are at [github.com/XoopsLanguages](https://github.com/XoopsLanguages), one repository per language. Some texts can still be in English; corrections are welcome there.

## XOOPS 2.7

1. Open the repository of your language, for example [french](https://github.com/XoopsLanguages/french/releases), and download the package for your version, such as `french-core-2.7.5.zip`.
2. Unpack it. The folder structure is the same as in XOOPS.
3. Copy the contents of its `htdocs` folder to the web root. **If you moved `xoops_lib`,** copy the files below `htdocs/xoops_lib` to the moved folder.
4. In the preferences, under **General Settings**, choose the new **Default language**.

On a finished site, do not copy the folder `install` of the package. It is only needed before an installation.

Titles of blocks that already exist stay in the language of the installation. You can change them in the administration of blocks.

## XOOPS 2.8

Open **System → Languages**. There you can download and install language packs, choose the default language and enable several languages at once. Visitors choose theirs in the Language block, and users in their profile. [Build a multilingual site](multilingual.md) shows every step with pictures.

If your server has no access to the Internet, copy the files by hand as described for 2.7.

> The first test release, 2.8.0 Alpha 1, can bring the folder `install` back when you install a language. Delete it afterwards.
