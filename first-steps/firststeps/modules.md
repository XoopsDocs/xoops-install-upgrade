# Add a module

Modules add functions to your site: articles, forums, calendars, galleries and more.

## Where to find modules

* [XoopsModules27x](https://github.com/XoopsModules27x): modules for XOOPS 2.7
* [XoopsModules25x](https://github.com/XoopsModules25x): the large collection from the time of XOOPS 2.5. Many of these modules also run on 2.7, but not all. Read the notes of the module before you install it.

The release notes of XOOPS name modules that were released together with it. For 2.7.5 these are [Publisher 2.0.0](https://github.com/mambax7/publisher/releases/tag/v2.0.0) \(articles\), [NewBB 5.1.0](https://github.com/mambax7/newbb/releases/tag/v5.1.0) \(forum\) and [XoopsPoll 2.1.0](https://github.com/mambax7/xoopspoll/releases/tag/v2.1.0) \(polls\).

> **XOOPS 2.8:** Modules need templates that work with Smarty 5. Test a module on a copy of your site first.

## Example: Publisher

1. Open the releases page of the module and download the package. It is listed under **Assets**.

   ![Releases of a module](../../.gitbook/assets/module-github-02.png)

2. Unpack it on your computer.

   ![The unpacked package](../../.gitbook/assets/module-extract-01.png)

3. The folder must have the name of the module only: `publisher`, not `publisher-2.0.0`. Rename it if necessary.
4. Upload it to the folder `modules` of your site.

   ![Upload the module](../../.gitbook/assets/module-upload-01.png)

5. In the administration area, open **Modules** and select **Install module**. The number behind it says how many modules are waiting.

   ![Modules](../../.gitbook/assets/module-install-02.png)

6. Select the green plus sign of the module and confirm.

   ![Install the module](../../.gitbook/assets/module-install-03.png)

XOOPS shows what it did. Then open the module, create the first categories, and check who may read and write under its permissions.

This is Publisher with its sample articles:

![Articles in Publisher](../../.gitbook/assets/add-module-06.png)

## Update a module

Back up files and database, copy the new files over the old ones, and select **Update** for this module under **Modules**.
